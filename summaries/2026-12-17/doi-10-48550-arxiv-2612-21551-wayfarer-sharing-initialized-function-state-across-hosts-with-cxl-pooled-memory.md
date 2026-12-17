## 论文针对什么问题

论文针对 serverless 平台中冷启动与负载均衡之间的根本矛盾：平台为避免冷启动会保留 warm instances，但 warm instance 的已初始化状态只存在于单个 host 上。请求要么被调度到该 host，导致负载集中；要么分散到其他 host，导致更多冷启动。现有系统因此不得不在“局部性”和“负载均衡”之间进行权衡。

论文进一步引用 trace analysis 指出状态重复问题：resident instances 峰值达到 7,818 个，却只对应 451 个不同函数；76.4% 的实例创建属于同一函数已有实例运行时的 scale-out。

作者认为 CXL pooled memory 有潜力让每个 host 从共享 snapshot 启动函数，但现有 serverless 系统没有解决三个新问题：

1. **非一致性 CXL pool 上的缓存一致性问题**：不同 host 看不到彼此的 cache 更新，可能读到 stale 或 half-written snapshot。
2. **文件系统状态缺失**：snapshot 只保存进程状态，不保存初始化过程中创建的文件；恢复后的函数打开这些文件时会失败。
3. **恢复成本因函数而异**：不同函数从 snapshot 恢复所需的时间和内存差异很大，单一 provision 策略无法适用于所有函数。

## 提出了什么解决方案

论文提出 **Wayfarer**：一个将已初始化函数状态作为 rack 级共享资源、构建在真实 CXL pooled memory 上的 serverless 系统。

核心思路是：

- 每个函数只捕获一次 snapshot，且该 snapshot 包含初始化生成的文件。
- snapshot 只发布一次，之后所有 host 以只读方式访问；无需硬件缓存一致性即可安全共享。
- 任意 host 可以直接从 CXL pool 恢复函数，无需复制或 staging 文件。
- 按函数测量 snapshot restore 和 repurposing（复用其他函数的 idle sandbox）的成本，由函数的 latency SLO 决定请求的服务方式以及保留哪些 idle instances。

Wayfarer 通过三个关键设计实现上述目标：

1. **Per-host CXL arbitrator**：通过单写者、不可变 snapshot 协议，在非一致性 CXL 主机间安全共享 snapshot。
2. **FS-template**：将进程内存与初始化文件系统状态一起共享。
3. **Function-aware scheduler**：基于 SLO 选择 warm reuse、delayed warm start、repurposing 或 restore。

论文总结的主要贡献包括：识别 host-local 初始化状态带来的 locality–load-balance 权衡；在真实非一致性 CXL pooled memory 上设计 cluster-wide serverless snapshots；引入 FS-template 直接从 CXL 内存共享初始化文件；开发 function-aware scheduler 根据 SLO 在多种 provisioning 方法间选择。

## 具体是怎么做的

论文在 OpenWhisk 上实现了真实多主机 CXL pooled memory 原型，集成 snapshot coordination、FS-template 和 function-aware scheduling。根据提供的摘要和正文摘录，具体机制如下：

### 1. Per-host CXL arbitrator

- 强制 **single-writer, immutable-snapshot protocol**：一个 host 独占构建并发布 snapshot；发布后其他所有 host 只读访问，实例自身的修改保持私有。
- 在发布和首次访问时执行显式 cache flush 和 invalidation，从而在无跨主机硬件一致性的前提下保证一致性。
- 不依赖硬件 cache coherence；通过软件协议保证跨主机共享安全。

### 2. FS-template

- 将文件系统状态划分为三部分：
  - 本地不可变 runtime image。
  - CXL pooled memory 中的 initialized files。
  - 本地 DRAM 中的 per-instance modifications。
- 初始化文件直接在 CXL 层构建，并与进程 snapshot 一起 seal。
- 恢复主机可以直接从 pool 映射这些文件，无需复制或 staging files。
- 这样解决了 snapshot 中缺少初始化文件的问题，使恢复后的函数能正常打开初始化时创建的文件。

### 3. Function-aware scheduler

- 按函数测量两种 provisioning 方式的成本：
  - **restore**：从 snapshot 恢复实例。
  - **repurposing**：复用另一个函数的 idle sandbox，可能跳过 sandbox 创建甚至初始化。
- 根据每个函数的 latency SLO 判断：
  - 能承受 restore 成本的函数：可以释放 idle instances。
  - 需要 repurposing 的函数：依赖 donor sandboxes。
  - 两者都不能承受的函数：保留 warm instances。
- 调度器根据请求的 remaining deadline，在等待 warm instance、repurposing 和 restore 之间进行选择。
- 摘要没有提供这些函数成本测量是在线还是离线、是否动态更新的细节。

表 I 对比了多个现有系统在 load balancing、restore、repurposing、SLO-driven choice 四个维度上的支持情况：Wayfarer 是唯一全部支持的系统；OpenWhisk 和 Flame 仅支持负载均衡；RainbowCake 部分支持负载均衡和 repurposing；CiDRE 部分支持负载均衡；TrEnv 支持负载均衡、restore 和 repurposing，但不支持 SLO 驱动选择；CXLfork 部分支持负载均衡和 restore，但它的 SLO 用于 page tiering，而不是选择 provisioning 方法。

## 取得了什么效果

根据摘要提供的评估结果：

- 在真实多主机 CXL pooled memory 原型上，使用 135 个函数进行端到端评估。
- 与最先进的 pooled-snapshot 系统（正文中引用为 TrEnv [24]）相比：
  - **实例数量减少超过 4 倍**（over 4× fewer instances）。
  - **本地内存最多减少 27%**（up to 27% less local memory）。
  - **P99 响应延迟最多降低 4.3 倍**（reducing P99 response latency by up to 4.3×），且没有牺牲 SLO satisfaction。
- 论文总结称，Wayfarer 通过让初始化的进程和文件系统状态跨 host 可用，实现了负载均衡放置而无需重建函数状态，并能在 SLO 允许时释放 idle instances。

摘要和提供的正文摘录未给出具体硬件配置、主机数量、CXL 延迟/带宽参数、工作负载详细组成等实验设置细节。

## 旁观者视角的问题与不足

基于摘要和正文摘录，以下几点值得读者注意：

1. **实验硬件与规模细节不透明**：摘要只提到“real multi-host CXL pooled memory prototype”，但未给出主机数量、CPU 型号、CXL 设备类型/版本、内存容量等关键参数。这会影响对该系统在实际部署环境中收益的外部效度评估。

2. **显式 cache flush/invalidation 的开销未量化**：Wayfarer 依赖发布和首次访问时的显式 cache flush 和 invalidation 来保证一致性。摘要和正文摘录没有单独给出这些操作的开销，而它可能影响 snapshot 发布延迟和首次访问延迟。如果该开销较大，可能削弱整体收益，尤其对短生命周期函数更明显。

3. **FS-template 的可写语义未详细说明**：摘要说明 per-instance modifications 保存在本地 DRAM，但正文摘录没有进一步描述多实例对共享 initialized files 的并发写、写冲突、文件描述符或 mmap 跨主机语义。这与 copy-on-write 如何协同、是否会产生额外数据复制或一致性开销，仍不清楚。

4. **SLO 决策模型的动态性不明确**：调度器需要按函数测量 restore 和 repurposing 成本，但摘要未说明这些测量是离线 profile 还是在线自适应、是否随工作负载变化动态更新。如果函数行为随时间变化，静态的 SLO 决策可能失效。

5. **基线对比范围有限**：摘要只明确与“state-of-the-art pooled-snapshot system”（即 TrEnv [24]）进行性能比较。表 I 列出了 OpenWhisk、Flame、RainbowCake、CiDRE、CXLfork 等系统，但摘要和正文摘录未表明是否对这些系统做了同等性能对比。因此“4× fewer instances”“27% less local memory”等提升应理解为相对特定基线的结果。

6. **实例数和内存收益指标的同步性未说明**：摘要中“over 4× fewer instances”和“up to 27% less local memory”是两个独立指标，不一定在同一条件下同时达到。原句使用“and”连接，但未说明它们是否来自相同实验配置或工作负载。

## 值得继续追踪的点

- **CXL 一致性协议的扩展性**：Wayfarer 的 single-writer、immutable-snapshot 协议是否适用于更大规模（更多主机、多个 CXL pool）、故障恢复和动态加入/退出主机等场景。
- **文件系统共享的隔离与安全**：FS-template 如何保证不同租户/函数之间的文件隔离、权限控制，以及共享 initialized files 时的安全边界。
- **SLO 调度策略的在线自适应**：是否能够根据实时负载和函数行为变化动态更新 restore/repurposing 成本模型，而不是依赖一次性测量。
- **与真实 CXL 硬件特性的协同**：未来 CXL 3.0/类内存池管理器的硬件特性（如内存池级 cache、共享一致性域、内存 tiering）能否简化或增强 Wayfarer 的软件协议。
- **更多工作负载和函数类型**：对冷启动敏感的长初始化函数、短生命周期函数、文件密集型函数等更广泛负载下的表现。
- **本地内存 vs 池化内存的权衡**：CXL 池化内存的延迟/带宽与本地 DRAM 存在差距；需要跟踪 shared snapshot 访问模式是否引入额外性能瓶颈。

## 元数据与链接

- **标题**：WAYFARER: Sharing Initialized Function State Across Hosts with CXL Pooled Memory
- **作者**：Igjae Kim, Hongjin Kim, Kwanghoon Choi, Minho Ha, Jaehyuk Huh
- **来源**：openalex
- **Venue**：arXiv
- **DOI**：10.48550/arxiv.2612.21551
- **原文链接**：https://doi.org/10.48550/arxiv.2612.21551
- **PDF链接**：https://arxiv.org/pdf/2612.21551
- **匹配主题**：tiered-memory
- **相关性分数**：9
