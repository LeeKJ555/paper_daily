## 论文针对什么问题

该记录不是完整的论文正文，而是 HPCA 2027 论文《CXLens》的数据型 artifact。它针对的问题是：复现《CXLens》Table VI 时，需要 4 个应用 workload 在 CXL 设备上的应用内存 traces；该记录专门提供这些 traces，以便与主 artifact（代码、脚本和其他输入）配合，使 Table VI 的仿真能够与作者数据核对。

摘要未提供《CXLens》论文本身要解决的研究问题、系统设计或核心结论。

## 提出了什么解决方案

该记录将 Table VI 所需的 4 类 workload 应用内存 traces 打包为 4 个 tar 归档，共 10.5 GiB，作为独立数据记录发布。它需要与主 artifact 配合使用，主 artifact 地址为：

- https://doi.org/10.5281/zenodo.24968492
- https://github.com/Jangseon-park/CXLens-AE

摘要未提供《CXLens》论文的整体系统方案、CXL/tiered-memory 管理策略或具体机制。

## 具体是怎么做的

记录包含 4 个归档，每个归档对应一个 workload，命名格式为 `cxlens-table6-traces-<workload>.tar`：

- `milvus_hnsw`：Milvus 向量搜索，HNSW 索引
- `milvus_ivf_flat`：Milvus 向量搜索，IVF-FLAT 索引
- `llama_decode_olmoe1b7b_c8`：llama.cpp 解码，OLMoE
- `llama_decode_phi3_c8`：llama.cpp 解码，Phi-3

每个 workload 都在 8 台主机上采集 traces。

使用方式如下：下载并解压所有归档到同一目录，使 `<folder>/batch_t8/<workload>/` 存在；然后在 artifact 根目录执行：

```bash
cd experiments/table6_applications
python3 run.py --check --traces <folder>
python3 run.py --traces <folder>
python3 plot.py
```

其中 `run.py` 会对每个 workload 在两种 CXL 设备上进行仿真，并与作者数据对比；对应 README 列出了每个 workload 的运行时间和内存。只有 Table VI 需要这些 traces，该 artifact 的其他实验不需要此记录。

## 取得了什么效果

摘要未给出 Table VI 的具体性能数据、仿真对比结果或结论。从数据可复现性角度看，该记录的效果是：提供了 4 个 workload 在 8 台主机上的应用内存 traces，总数据量 10.5 GiB，使 Table VI 的仿真复现成为可能。

原文摘录/摘要未提供足够信息以评估《CXLens》论文本身的性能收益、能效、开销或 tiered-memory 效果。

## 旁观者视角的问题与不足

- 该记录只是数据工件，不包含论文正文、方法、系统设计、评估指标或结论，无法仅凭它判断《CXLens》的完整贡献。
- 摘要未说明 trace 格式、采集条件、主机配置、CXL 设备参数、trace 长度/规模、时间粒度等关键信息，难以独立理解数据语义。
- 覆盖范围有限：只有 4 个 workload，主要是 Milvus 向量搜索和 llama.cpp 解码的两组变体；每个 workload 固定为 8 台主机，可能不足以代表更广泛的 tiered-memory / CXL 负载。
- 使用门槛较高：需要下载 10.5 GiB 数据，依赖主 artifact、Python 环境和指定目录结构；摘要未说明 `run.py --check` 的依赖或运行时间。
- 验证方式是与作者数据对比，摘要没有说明这种对比的指标、容差或独立校准方式。
- “HPCA 2027” 引用的是未来会议，当前记录来自 Zenodo，可能存在正式论文版本或同行评审状态上的不确定性。

## 值得继续追踪的点

- 《CXLens》论文的正式版本及其 Table VI 的实验结果和讨论。
- 主 artifact 的代码、脚本、README 和其他实验：  
  - https://doi.org/10.5281/zenodo.24968492  
  - https://github.com/Jangseon-park/CXLens-AE
- 这些 traces 的格式、采集方法，以及能否复用到其他 CXL / tiered-memory 实验。
- `run.py` 中两种 CXL 设备的仿真模型、与作者数据对比的指标，以及 Table VI 之外的实验是否也需要类似 trace 数据。
- 不同 ANN 索引（HNSW、IVF-FLAT）和不同 LLM 模型（OLMoE、Phi-3）在 CXL 设备上的内存行为差异。

## 元数据与链接

- 标题：CXLens (HPCA 2027) artifact: application traces for Table VI
- 作者：J. Park
- 来源：OpenAlex
- Venue：Zenodo (CERN European Organization for Nuclear Research)
- DOI：10.5281/zenodo.24969517
- 原文链接：https://doi.org/10.5281/zenodo.24969517
- PDF 链接：https://doi.org/10.5281/zenodo.24969517
- 匹配主题：tiered-memory
- 相关性分数：9
- 摘要：该记录包含用于论文《CXLens》（HPCA 2027）Table VI 的应用内存 traces。共 4 个归档，总 10.5 GiB；每个 workload 在 8 台主机上采集。与主 artifact 配合，可运行 `run.py` 对 CXL 设备进行仿真并与作者数据对比。只有 Table VI 需要这些 traces。
