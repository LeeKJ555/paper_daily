## 论文针对什么问题

CXL（Compute Express Link）可以扩展服务器内存容量，但 CXL tier 的访问延迟更高、带宽更低，当流量进入 CXL tier 时会暴露较长的内存 stall。已有工作主要把它当成数据放置问题，通过 tier-aware placement 将性能关键数据保留在 DRAM 中，从而减少 CXL 流量和内存 stall。

但即使经过放置优化，残余的 CXL-induced stall 仍会造成处理器侧“over-powering”问题：处理器在等待内存响应时仍处于主动时钟周期并消耗功耗，而这些内存响应对核心频率并不敏感。简单地降低频率并不充分：同样的降频动作在 CXL-stall 主导阶段可以节能，但在 compute-sensitive 阶段会显著损害性能。因此 DVFS 是否有利，取决于 placement 之后剩余的 CXL 流量以及当前执行阶段。动态放置策略还会持续改变 CXL/DRAM 的流量比例，使该问题更难建模和控制。

## 提出了什么解决方案

论文提出 TierScale，一个面向 CXL-enabled tiered memory 的运行时功耗管理系统。TierScale 的目标是在用户指定的 slowdown budget 内降低处理器侧能耗。

其基本思路是：在每个控制周期中，利用 PMU 计数器和 PEBS 得到的 CXL 流量信息，预测每个候选核心频率下的性能 slowdown 和能耗，然后选择在 slowdown budget 内最小化 joint energy-slowdown cost 的频率。性能与能耗模型在目标平台上离线训练一次，在线使用时无需针对每个应用重新训练。

## 具体是怎么做的

根据摘要，TierScale 的工作方式如下：

- 按 control epoch 周期性地进行 DVFS 决策。
- 输入信号包括 PMU counters 和 PEBS-derived CXL traffic 信息。
- 对每个候选核心频率，预测其对应用造成的 slowdown 和对应的 energy。
- 在用户指定的 slowdown budget 约束下，选择最小化 joint energy-slowdown cost 的频率。
- 模型在目标平台上离线训练一次，在线直接复用。

摘要未提供以下实现细节：具体控制周期长度、使用了哪些 PMU 事件、PEBS 如何采样并推导 CXL 流量、joint energy-slowdown cost 函数形式、模型结构和训练方法、以及如何保证每个周期都满足 slowdown budget。原文摘录/摘要未提供足够信息。

## 取得了什么效果

在真实 CXL-enabled server 上的评估结果显示：

- TierScale 能够根据 CXL stall dominated 和 compute sensitive 阶段自适应调整频率。
- 相比 Linux 默认功耗管理策略 schedutil，TierScale 最高节能 27.9%，平均性能损失约 2.2%。
- 相比某个 state-of-the-art energy-saving DVFS 方案，TierScale 最多多节能 22.2%。

摘要未给出具体负载、benchmark、硬件平台、CXL 设备型号、slowdown budget 设置、功耗测量范围以及结果分布。原文摘录/摘要未提供足够信息。

## 旁观者视角的问题与不足

- 摘要只报告了最高节能和平均性能损失，没有给出不同 slowdown budget 下的能耗/性能曲线或分布，因此难以判断 TierScale 在严格性能/QoS 约束下是否能稳定满足预算。
- 依赖 PMU + PEBS 获取 CXL 流量信息，摘要未说明 PEBS 采样开销、采样精度，以及短时 CXL stall、突发流量或多核并发场景下信号噪声对频率决策的影响。
- “offline trained once on target platform” 意味着模型可能绑定目标平台特性，包括 CXL 设备代际、BIOS/固件、NUMA 拓扑、温度和 leakage 等；跨平台部署、长期运行漂移和再训练成本未说明。
- 摘要没有说明对比的 state-of-the-art energy-saving DVFS 具体是什么方案，也未说明对比时是否施加相同的 slowdown budget 或 QoS 约束，因此 “22.2% more energy saving” 的公平性和增益来源需要进一步确认。
- TierScale 与动态 placement 策略之间存在相互影响：placement 不断改变 CXL/DRAM 流量比例，可能导致 DVFS 决策滞后或控制回路不稳定，摘要未讨论该交互。
- 摘要没有说明能耗统计边界，例如是否包含处理器、DRAM、CXL 设备以及风扇/散热功耗，也未说明是否与其他节能机制如 C-states 叠加。

## 值得继续追踪的点

- TierScale 的详细建模方法：具体 PMU 事件、PEBS 推导 CXL traffic 的方式、energy-slowdown cost 函数、候选频率搜索策略。
- 在动态 CXL placement 策略下，TierScale 的闭环行为，以及是否可能把 DVFS 信号反馈给放置策略，形成更强的协同优化。
- 不同 slowdown budget、不同负载类型，尤其是延迟敏感型应用下，TierScale 是否能稳定满足性能约束。
- 模型跨平台迁移能力：从单机离线训练到多 socket、多 CXL 设备、内存池化环境时是否需要在线校准或再训练。
- TierScale 与 C-states、uncore frequency、memory frequency/voltage scaling 等机制的协同收益与冲突。
- 是否公开代码、数据集和复现脚本。

## 元数据与链接

- 标题：TierScale: Power Management for CXL-Enabled Tiered Memory
- 作者：H. Park, Gyeongseo Park, Ki-Dong Kang, Seunghak Lee, Changdae Kim, Daehoon Kim
- Venue：International Middleware Conference
- DOI：10.1145/3801927.3858641
- 原文链接：https://doi.org/10.1145/3801927.3858641
- PDF 链接：https://doi.org/10.1145/3801927.3858641
- 来源：openalex
- 匹配主题：tiered-memory
- 相关性分数：14
