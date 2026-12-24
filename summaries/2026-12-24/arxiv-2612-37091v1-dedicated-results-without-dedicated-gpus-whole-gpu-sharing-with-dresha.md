## 论文针对什么问题

- 在大语言模型（LLM）时代，GPU 资源稀缺，两类工作负载争抢 GPU：
  - **Resident workloads**：LLM 推理服务、训练任务、模型评测等，运行数小时到数天，启动成本高，生命周期内持续占用 GPU。
  - **Burst tests**：GPU kernel tuning、smoke tests、correctness tests 等，单次占用时间短，但要求准确的计时、正确的结果和故障隔离。
- 传统做法是 burst tests 独占 GPU，以确保计时准确、结果正确、故障隔离，并且能尽快启动。这导致团队需要预留大量 GPU，而这些 GPU 大部分时间处于空闲状态。
- 理论上可以让 burst tests 与 resident workloads 或其他 burst tests 共享 GPU，并利用 resident workloads 的空闲气泡和未使用的保留内存，从而减少浪费。
- 但现有 GPU 共享机制存在根本矛盾：要么扭曲 burst test 的计时结果，要么严重拖慢 resident workloads。论文要解决的是：**在不牺牲 resident workload SLO 的前提下，让 burst tests 获得接近独占 GPU 的计时保真度、正确性和隔离性。**

## 提出了什么解决方案

论文提出 **Dresha**，一个位于应用程序与 GPU 驱动之间的 GPU 共享层，并明确**不修改应用和 GPU 驱动**。核心机制包括：

1. **Stream-boundary switching**：在内核边界或 resident workload 的空闲气泡中切换整个 GPU 的控制权，且不丢失 GPU 状态；从而为 burst tests 提供毫秒级独占窗口，达到接近专用 GPU 的性能。
2. **Elastic isolation domain**：将每个 burst test 的故障限制在私有 context 中，并虚拟化 reserved memory，支持按需、就地重新分配内存；这样 burst tests 可以利用未使用的保留内存，而不必卸载 resident workload。
3. **SLO-aware co-scheduler**：根据每个工作负载的目标 SLO 为每个独占窗口做预算，确保 resident services 始终满足其 SLO，同时尽量接纳 burst tests。

整体思路是：在 GPU 驱动之上、应用之下引入一个细粒度调度和隔离层，用“时间窗口 + 内存虚拟化 + SLO 预算”同时满足 resident workloads 的稳定性和 burst tests 的独占式精度。

## 具体是怎么做的

由于开放 PDF 正文摘录只包含摘要和部分引言，完整实现细节并未提供；以下为基于现有材料能确认的设计要点：

- **部署位置**：Dresha 作为 GPU sharing layer 位于 applications 与 GPU driver 之间，应用和驱动均无需修改。
- **切换粒度与时机**：通过 stream-boundary switching，在 kernel 之间或 idle bubbles 中交接整个 GPU。窗口为毫秒级，因此 burst test 在窗口内就像独占 GPU 一样运行，避免时间片轮转造成的计时失真。
- **状态与隔离**：切换过程“without losing state”，说明它不只是简单暂停/恢复，而是能保留执行上下文。弹性隔离域用私有 context 约束每个测试的故障，防止故障扩散。
- **内存利用**：弹性隔离域对 reserved memory 做虚拟化，实现 on-demand、in-place reassignment；这意味着 resident workload 已保留但暂时不用的 GPU 内存可以被 burst tests 使用，而不需要 resident workload 释放或重启。
- **调度约束**：SLO-aware co-scheduler 对每个窗口做预算，结合 resident workload 的 SLO 目标来决定何时、给 burst tests 分配多大窗口。

原文摘录还给出了一些动机数据，例如生产集群 trace 显示 GPU 经常分配但未充分利用，inference services 约 40% 的持有时间处于空闲；H100 上单个 burst test 分为 start、imports、context、build、warm-up、100 trials、exit 等阶段。但关于 stream-boundary 检测、状态保存/恢复、内存虚拟化实现、调度算法等具体技术方案，**原文摘录/摘要未提供足够信息**。

## 取得了什么效果

根据摘要和开放摘录：

- **实验环境**：在 H100 和 H200 GPU 上，与 inference services 和 distributed training jobs 一起运行；对比了九种共享方法，包括 MPS、XSched、Pause、Dresha 等。
- **单点结果**：在一个中等负载的 serving GPU 上，Dresha 是九种共享方法中唯一能够同时做到以下三点的方法：
  1. 保持服务满足其 SLO；
  2. 保持 burst tests 的计时准确；
  3. 跟上到达的 burst tests。
- **整体结果**：
  - burst test 的 **median timings 保持在专用 GPU 的 1% 以内**；
  - resident workloads 能保持其单独运行时可以满足的目标；
  - burst tests 能运行在 resident workloads 的空闲气泡和未使用的保留内存中。
- 图1（开放摘录）还给出了对比数字：resident workload step time 相对 SLO 的数值包括 Pause 5.9×、MPS 3.7×、Dresha 0.6×、XSched 0.5×（按文本出现顺序）；burst test 在 p95 的时序保真度出现 1.2×、27.8×、1.01×、1.006× 等数字。但摘录未明确这些 p95 数字到具体方法的映射，需谨慎解读。摘要只强调 median 1% 以内，未给出 Dresha 自身的 p95/p99 或最大偏差数据。

## 旁观者视角的问题与不足

- **信息完整性不足**：当前开放 PDF 只包含摘要和引言开头，缺少系统架构、实现细节、调度算法、隔离机制和完整实验数据。因此很多结论目前只能基于摘要和个别图注判断。
- **长尾指标未被充分说明**：摘要突出 median timings 在专用 GPU 的 1% 以内，但 burst tests 的开发者/autotuner 场景通常更关心 p95、p99 或最大偏差。图1(c) 中出现了 27.8× 这样的 p95 保真度数字，说明部分对比方法长尾很差；但 Dresha 自身在 p95 或 p99 上的表现没有在摘要中给出。
- **“dedicated-GPU performance”的论证依赖 median**：1% 的 median timing fidelity 不一定等于所有 burst tests 在所有负载下都等同独占 GPU。例如多 stream、设备同步、CPU-GPU 交互、动态 kernel 启动等复杂情况下，stream-boundary switching 是否仍能保证计时准确，现有材料无法判断。
- **兼容性与工程风险未披露**：论文声称不修改应用和驱动，但 GPU sharing layer 通常需要拦截 CUDA/Driver API。对 CUDA Graphs、多进程、动态/静态链接、不同驱动版本、MIG/vGPU 环境等的兼容性在现有材料中完全没有说明。
- **内存虚拟化与隔离域的潜在代价**：on-demand、in-place reassignment 可能引入地址翻译、页表切换、内存碎片或额外的延迟抖动；fault isolation 的边界强度和安全性也未展开。如果这些机制带来新的性能抖动，可能影响 resident SLO。
- **调度算法细节缺失**：SLO-aware co-scheduler 如何获取各 workload 的目标、如何预测 idle bubbles、如何避免 burst tests 排队过长或多租户目标冲突，均未在摘录中给出。图1(b) 中 XSched 的 resident step time 也低于 SLO，但全文摘要称只有 Dresha 同时满足 SLO、时序准确和跟上到达测试，说明影响因素不止 SLO；完整论文需要解释这一点。
- **开源代码对应关系**：开源链接为 `https://github.com/myonie-git/PAOD`，但论文名是 Dresha，二者关系、代码完整性和可复现性在开放摘录中没有说明。

## 值得继续追踪的点

- **完整系统架构与实现**：Dresha 如何拦截 GPU API、识别 stream boundary、保存/恢复 GPU 状态，以及与不同 GPU driver 交互。
- **Elastic isolation domain 细节**：私有 context 的创建、销毁和切换开销；reserved memory 虚拟化与 in-place reassignment 的具体实现，以及它对 GPU page faults、UVM、多进程共享的影响。
- **SLO-aware co-scheduler 算法**：窗口长度如何选择、idle bubble 如何预测、预算如何更新，以及在高负载、突发测试到达率增加时是否仍能保持 resident SLO。
- **长尾与极端场景评估**：p95/p99、最大计时偏差、硬件代际差异（H100/H200 之外）、不同 resident workload 类型（推理、训练、混合）和不同 burst test 类型下的表现。
- **与现有机制的完整对比**：MPS、MIG、CUDA preemption、time-slicing、XSched、Pause 等方案在 timing fidelity、SLO 保真度、隔离性和排队延迟上的系统差异。
- **生产部署可行性**：能否在实际集群中回收大量空闲 GPU/内存，是否引入运维复杂度、安全边界或故障恢复问题。
- **开源 PAOD 与论文 Dresha 的关系**：代码是否实现了论文所有机制，能否复现 H100/H200 实验结果。

## 元数据与链接

| 字段 | 内容 |
|------|------|
| 标题 | Dedicated Results Without Dedicated GPUs: Whole-GPU Sharing with Dresha |
| 作者 | Yicheng Xing, Dahu Feng, Luping Shi, Rong Zhao |
| 来源 | arXiv |
| Venue | arXiv cs.DC, cs.OS |
| DOI | N/A |
| 原文链接 | http://arxiv.org/abs/2612.37091v1 |
| PDF 链接 | https://arxiv.org/pdf/2612.37091v1 |
| 匹配主题 | os-kernel, systems |
| 相关性分数 | 8 |
