## 论文针对什么问题

- 当前大规模 ML 的 operator-level 工程（自定义 kernel、epilogue fusion、细粒度调度）仍普遍依赖 isolated microbenchmarks，把 kernel 时间当作独立且可加的量。
- 现代数据中心 GPU 常在绑定板级功率限制的状态下运行；持续负载下 BF16 GEMM 稳定在约 57% 的未节流 boost clock。板上固件周期性根据近期板级功率调整 SM 频率，因此相邻算子通过共享功率预算耦合。
- 这种“功率墙”推翻了 isolated benchmarking 的三个核心假设：
  1. 锁定时钟下更慢的 kernel 端到端可能反而更快；
  2. 当 layer 锁定到控制器采样周期时，更快的 kernel 可能带来零系统加速；
  3. 相同工作仅改变执行顺序，就会改变 runtime 和 board energy。
- 因此需要一种能在运行目标组合前，预测 kernel、fusion、schedule 在共享功率预算下交互的建模方法。

## 提出了什么解决方案

- 提出 **WattDelta**，一个 power-aware modeling framework。
- 核心做法：用 **locked-clock runtime** 和 **board-power curves** 取代标量 isolated timings。
- 从这些曲线出发，WattDelta 可以解释并预测候选 kernel、fusion、schedule 如何通过共享功率预算相互影响，而不必先实际运行目标组合。
- 模型显式刻画了板级功率控制器的闭环行为：周期读取功率、累计超额功率、core power budget、离散频率选择和恢复动态。

## 具体是怎么做的

- **功率控制律建模**：WattDelta 对 on-board firmware 的控制回路建模。给定板级功率 cap \(P_{cap}\)，每个 evaluation cycle \(k\) 读取 board power \(P_k\) 和 core-rail powers \(P_r\)；跟踪过去 \(N\) 个周期的累计超额功率：
  \[
  D_k = \sum_{i=k-N+1}^{k} (P_i - P_{cap})
  \]
  使用固定 repayment horizon \(\beta\) 和 target-band margin \(\delta\) 计算 core power budget：
  \[
  B_k = \text{clip}\left( P_{cap} - D_k/\beta,\; (1-\delta)P_{cap},\; (1+\delta)P_{cap} \right) - P_{\text{non-core}}
  \]
  然后在离散频率网格中选最高频率 \(f^*\)，使预测 core power 不超过 \(B_k\)：
  \[
  f^* = \max \left\{ f : \sum_{r\in R} \left( L_r + w_r f V_r(f)^\nu \right) \le B_k \right\}
  \]
  其中 \(P_{\text{non-core}}\) 是非核心板级功率，\(L_r\) 是泄漏估计，\(V_r(f)\) 是 V/F 表，\(\nu>1\) 是硬件电压功率指数，\(w_r\) 是观察到的活动因子。输出时钟立即降至 \(f^*\)，并按剩余差距的一半逐步恢复。
- **控制律验证**：通过一个服务器上的 thin driver shim 获取 4,795 次内部 firmware state reads（覆盖 3,575 cycles），Eq.(1) 在每个 cycle 都成立；Eq.(2) 在 98.9% 的 throttled cycles 中与精确 grid step 匹配。
- **预测框架**：WattDelta 结合 locked-clock runtime/board-power curves 和上述控制律进行 closed-loop replay（论文图注中出现 “Basic control-law replay”），在运行目标组合前预测其交互。
- **实验设计**：构建 representative BF16 Transformer projection 和 MLP block，包含 linear projections、normalization、gated activation、residual additions 等常见算子。围绕 custom tiled GEMMs 和 high-parallelism memory ops 的 Baseline，编译 10 个 numerically verified design paths，覆盖四个轴；正文摘录中给出了前两个轴的部分内容：
  - (i) GEMM tiling/implementation variants：No L2 Swizzle、Smaller GEMM Tiles、Low-Power Cooperative Tiles、Vendor GEMM；
  - (ii) operator fusions：Epilogue Fusion、Fused Residual+Norm；
  - 后续第 (iii)(iv) 轴内容在提供的正文摘录中截断。
- **Baselines**：与四个 baselines 比较，输入相同候选 kernel 和输入：
  - Short-Burst（triton.autotune 风格：25ms warmup + 100ms timing from idle at default cap）；
  - Iso-Lock（低 unthrottled clock lock 下的稳态 runtime）；
  - Iso-Wall（目标功率 cap 下 standalone 稳态 operator runtimes 之和）；
  - Le et al. [17]（线性频率平均，分别使用 published 80ms window 和 server-tuned \(W^*=T_{ctrl}\) 与 tuned idle-gap clock \(f_{idle}\)）。
- **评估方式**：跨两代数据中心 GPU 进行实验；通过改变 board power cap 作为受控探针，检验功率耦合因果性和模型泛化，而非单独作为优化目标。

## 取得了什么效果

- 跨两代数据中心 GPU，WattDelta 对真实 Transformer kernel designs 的排名方向准确率为 **92.2–99.3%**。
- 对 unseen short-window compositions 的预测中位误差为 **0.5%**。
- 暴露了静态 baselines 遗漏的 **controller phase-locking plateau**。
- 对 1,392 个 held-out schedules 的预测中位误差为 **0.4%**。
- 上述为摘要给出的主要指标；更细分的消融、尾部误差、具体 GPU 型号等未在提供的摘要/正文摘录中给出。

## 旁观者视角的问题与不足

- **控制律验证范围有限**：控制律的逐周期验证基于“one server”上的 4,795 次内部 firmware state reads；虽然结果报告跨两代 GPU，但正文摘录未说明控制律参数（\(T_{ctrl}, N, \beta, \delta\)、V/F 表等）在不同硬件/固件上是否稳定或如何校准。
- **未明确纳入 rail-current limiter**：正文提到第四个 rail-current limiter 在空间集中活动时会在 \(P_{cap}\) 以下绑定，但给出的控制律只约束总 board power 和 core-rail power，未显式建模该限制；这可能使 WattDelta 对空间功率集中的 kernel 组合预测偏乐观。
- **测量开销未量化**：框架依赖每个候选 kernel/schedule 的 locked-clock runtime 和 board-power curves，但摘要/正文摘录未说明获取这些曲线的成本（需要多少锁定频率点、采样时长、是否可复用），也未给出扩展到大规模搜索空间的可行性分析。
- **评估工作负载较窄**：实验围绕 BF16 Transformer projection/MLP block，设计路径仅 10 条；未在提供的材料中看到 FP8、稀疏、混合精度、通信密集或更长序列、不同 batch size 下的结果。
- **指标以中值和方向准确率为主**：仅报告中位误差和方向准确率，缺少尾部误差、最大误差或最坏情况预测表现，而这些对调度决策可能更关键。
- **baseline 代表性有限**：比较的静态 baseline 包括 Iso-Lock 和 Iso-Wall 等，虽然能说明问题，但未明确与生产级 autotuner/compiler 的最新启发式或端到端搜索流程直接对比。
- **“phase-locking plateau”的实际利用不足**：论文暴露了控制器相位锁定平台，但提供材料未说明如何将该洞察转化为调度优化策略，仍停留在解释和预测层面。

## 值得继续追踪的点

- 将 WattDelta 集成到 kernel autotuner 和 compiler 的代价模型中，在功率约束下做 kernel/fusion/schedule 选择，替代 static timing。
- 扩展模型到更多数据中心 GPU 代际、固件版本、多 GPU 以及多租户/GPU 分片场景，验证功率控制律参数的鲁棒性和可移植性。
- 纳入 rail-current limiter 和空间功率集中效应，改进对混合 compute/memory 密集 kernel 的预测。
- 研究降低 locked-clock runtime/board-power curves 采集成本的方法，例如插值、采样或在线校准。
- 补充尾部误差、最坏情况预测，以及在更多工作负载（FP8、稀疏、通信、推理服务）和更大规模调度搜索中的评估。
- 探索如何利用 controller phase-locking plateau 设计调度策略，例如有意插入短算子或调整算子顺序来避免平台期。

## 元数据与链接

- 标题：WattDelta: Power-Aware Speedup Prediction for GPU Kernels and Schedules
- 作者：Dongliang Huang, Junwei Feng, Jiahao Zhang, Chenyu Liang, Baowen Chen, Xiaoling Zhou, Chengru Song, Yiqiao Liao
- 来源：arxiv
- Venue：arXiv cs.DC
- DOI：N/A
- 原文链接：http://arxiv.org/abs/2612.14635v1
- PDF链接：https://arxiv.org/pdf/2612.14635v1
- 匹配主题：os-kernel
- 相关性分数：9
