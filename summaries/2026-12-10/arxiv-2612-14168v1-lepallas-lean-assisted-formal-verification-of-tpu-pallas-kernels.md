## 论文针对什么问题

TPU Pallas kernels 被广泛用于大规模机器学习工作负载中的关键算子（如 FlashAttention、MoE grouped matmul、低精度量化等），但它们容易在以下方面出现微妙缺陷：

- block tiling（块级切分）
- output-block revisits（输出块重复访问）
- asynchronous DMA 同步
- 与 JAX 参考程序之间的行为差异

这些缺陷可能导致片上/片外越界访问、DMA 竞争、padding 泄漏、错误梯度、静默数值损坏甚至 core halt。传统手段难以应对：人工审查容易遗漏；单元测试只能覆盖少量输入和调度；agentic kernel 开发进一步放大审计负担；基于 LLM 的 code review 成本高、不确定且仍可能批准有缺陷代码。

现有 GPU 形式化验证工作（如 GPUVerify、Proof Wright、Lean 4 相关证明）不能直接迁移到 TPU Pallas kernels，因为它们面向的是 SIMT thread 执行模型等不同执行契约。TPU 具有不同的 tiling、VMEM、异步 DMA、混合精度 value flow 等特性，需要专门的验证框架。

## 提出了什么解决方案

论文提出 **LePallas**：一个基于 Lean 4 的形式化验证框架，声称仅使用 Lean 4 核心库、零自定义公理，直接在 TPU Pallas kernels 的 Mosaic MLIR 上进行验证。

LePallas 将验证拆分为两个互补工作流：

1. **独立执行安全验证**：对 lowered IR 解析出 AST，并对照 Lean 4 中的 TPU grid、VMEM、异步 DMA 执行模型，证明 kernel 遵守 tiling 与片上内存规则，且 DMA 传输无竞争。
2. **与 JAX 参考程序的功能等价验证**：将 kernel 的 Mosaic MLIR 与 JAX reference 分别通过两条独立翻译路径编码到共同 Lean 4 value model，证明它们在功能与数值上一致；同时辅以精度审计，捕获有限精度和舍入导致的数值偏差。

设计上依赖两个核心思想：

- **忠实且隔离的 IR 翻译**：确定性地把 Mosaic MLIR 编码为只读 Lean 4 定义，reference 翻译路径与 kernel 翻译路径严格分离，避免互相复制。
- **硬件忠实的 tensor memory 语义**：不是把 kernel 看作理想数组函数，而是在 lowered kernel 的 tiled memory layout、in-place scratchpad updates、异步 DMA 传输和 mixed-precision value flow 上直接证明性质。

## 具体是怎么做的

### 执行安全工作流

- 将 lowered Mosaic MLIR 解析为 AST。
- 在 Lean 4 中建立 TPU grids、VMEM memory、异步 DMA 的执行模型。
- 证明 kernel 满足 tiling 规则、VMEM bounds 与初始化、异步 DMA 同步和 race freedom。
- 明确覆盖 single-chip tiling、VMEM bounds and initialization、asynchronous DMA synchronization and race freedom。

### 功能等价与精度工作流

- 通过两个独立 translator 分别把 kernel Mosaic MLIR 和 JAX reference 翻译到共同的 Lean 4 value model。
- 证明精确代数等价，value domain 包括 extended rationals、integers、Booleans、32-bit bit-vectors。
- 该精确模型将 floating-point casts 抽象为恒等映射，并忽略舍入。
- 为捕获由 cast 和 finite-precision arithmetic 引起的数值错误，LePallas 附加一个 Lean-checked 的跨 IR precision audit，标记相对 reference 可能损失精度的 matmul precision、narrowing casts、reduction accumulators。

### 与执行模型相关的背景

- TPU 将 tensor 存在 off-chip HBM，在 on-chip VMEM 中处理 tile，scalar metadata 放在 SMEM。
- Pallas kernel 通过 compiler-managed tiling 和 explicit asynchronous DMA 在 HBM 与 VMEM 之间移动数据。
- Compiler-managed tiling 由 iteration grid `G` 等 primitives 控制：kernel body 在每个 grid point 上执行一次。

### 评估设置

- 在 242 个受支持的开源 TPU kernels 上做端到端评估，来源包括 JAX Pallas、MaxText、Tokamax、Qwix、JAXBench、vLLM tpu-inference 共 6 个生产库。
- 其中 202 个用于执行安全验证，240 个用于等价与精度验证，200 个同时包含在两个工作流中。

## 取得了什么效果

- **执行安全工作流**：202 个开源 TPU Pallas kernels 中，LePallas 认证了 138 个实现可靠；64 个未获认证的 kernel 中，有 26 个被确认存在违规。
- **JAX 等价工作流**：240 个开源 TPU Pallas kernels 中，认证了 155 个实现可靠；85 个未获认证的 kernel 中，有 39 个被确认存在违规。
- **联合结果**：两个工作流合计发现 51 个 distinct kernels 存在 confirmed violations，其中 39 个来自等价工作流，26 个来自执行安全工作流，14 个被两个工作流同时标记；共有 123 个 kernel 在两个工作流下都获得认证。
- 三类检查各自捕获了不同类型的问题：
  - reference-equivalence checking 暴露 trailing-block truncation 和 decay-clamping 错误；
  - execution-safety checking 捕获 tiling 和 DMA hazards；
  - precision audit 捕获 softmax maximum truncation，这类问题会被 exact rational equivalence 漏掉。

## 旁观者视角的问题与不足

- **验证成本与自动化程度未报告**：论文摘要和正文摘录只给出“认证/未认证/确认违规”的数量，没有给出单 kernel 平均验证时间、Lean proof 人时、proof script 规模、内存占用或失败重试成本。因此难以评估其在真实开发迭代中的可负担性。
- **未认证不等于有缺陷**：64 个未认证 kernel 中只有 26 个被确认违规，85 个未认证 kernel 中只有 39 个被确认违规；其余未认证 kernel 的状态没有解释。它们可能是因为证明能力/自动化不足而失败，而不是确实存在 bug。这会高估工具的 bug 发现效率，并低估证明失败率。
- **浮点处理仍是近似审计而非完全形式化**：精确模型将浮点 cast 视为 identity 并忽略舍入，通过 precision audit 只标记 matmul precision、narrowing casts、reduction accumulators 等模式。对于通用浮点舍入、误差累积、复杂数值等价是否覆盖，原文摘录没有给出证明完整性保证；依赖静态 flag 可能存在漏报。
- **执行安全范围可能仅限于单芯片**：正文摘录明确提到 “single-chip tiling” 和单芯片执行模型，未涉及 multi-chip、TPU slice、跨芯片 HBM 一致性等生产部署中可能出现的问题。
- **评估集与工业代表性有限**：实验基于 242 个开源 kernels，虽来自多个生产库，但未说明 kernel 规模、复杂度分布、是否包含私有/大规模生产内核，也未说明失败 kernel 的修复情况或后续验证。结果外推到 Google 内部 TPU 生态时需要谨慎。
- **对 MLIR lowering 和 Lean 4 工具链的维护成本未讨论**：框架依赖 Mosaic MLIR 的具体 lowering 形式和 Lean 4 核心库；如果 Pallas/Mosaic 升级或 lowering 规则变化，翻译器和证明是否需要大量人工调整，原文未提供信息。

## 值得继续追踪的点

- LePallas 是否以及如何扩展到多芯片、多核 TPU 执行模型，以及跨芯片 HBM 一致性、collective DMA 等更复杂同步模式。
- 精度审计是否可以扩展为对 IEEE 754 浮点语义的完整形式化验证，而不是仅对特定模式做 static flag。
- 未认证 kernel 的失败原因分类：哪些是 prover 能力不足，哪些是 kernel 确实违规；以及证明自动化能否进一步提升以减少人工介入。
- LePallas 与 agentic kernel development 流水线的集成方式：是否能在代码生成后自动触发验证，形成闭环。
- 证明框架对 Mosaic MLIR lowering 版本变化的鲁棒性，以及维护翻译器和 Lean 执行模型所需的工程成本。
- 是否可以将“忠实隔离 IR 翻译 + 共同 value model”的方法迁移到其他 MLIR-based DSL 或 GPU/TPU 之外的加速器。

## 元数据与链接

- **标题**：LePallas: Lean-Assisted Formal Verification of TPU Pallas Kernels
- **作者**：Tianle Liu, Zeyu Wang, Sihan Liu, Yiheng Duan, Chuan He, Liang Liu
- **来源**：arxiv
- **Venue**：arXiv cs.LG, cs.LO, cs.PF, cs.PL
- **DOI**：N/A
- **原文链接**：[http://arxiv.org/abs/2612.14168v1](http://arxiv.org/abs/2612.14168v1)
- **PDF 链接**：[https://arxiv.org/pdf/2612.14168v1](https://arxiv.org/pdf/2612.14168v1)
- **匹配主题**：os-kernel
- **相关性分数**：9
