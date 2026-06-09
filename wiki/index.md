# Knowledge Base Index

全局知识目录。每个 wiki 页面应在此登记。

---

## Concepts

| Page | Summary | Updated |
|------|---------|---------|
| [[wiki/guide.md]] | 项目使用说明：目录结构、工作流、最佳实践、常见问题 | 2026-06-08 |
| [[wiki/ai/vllm.md]] | vLLM 推理引擎：LLMEngine 架构、Scheduler 调度、BlockManager、Prefix Caching、CUDA Graphs 五模式 | 2026-06-09 |
| [[wiki/ai/paged-attention.md]] | PagedAttention 完整原理：OS 分页类比、Block Table、Copy-on-Write、CUDA Kernel 实现 | 2026-06-09 |
| [[wiki/ai/kv-cache.md]] | KV Cache 机制：Prefill/Decode 阶段、碎片化问题、显存计算、vLLM 管理方式 | 2026-06-08 |
| [[wiki/ai/token-economics.md]] | Token 经济学：Token 三重属性、CES 生产函数、四维分析框架（微观/中观/宏观/安全）、五大趋势与机会 | 2026-06-08 |
| [[wiki/ai/disaggregated-inference.md]] | 分离式推理架构：PD 分离动机（TTFT/TPOT 权衡）、DistServe、Batching 演进、Chunked Prefills（Sarathi-Serve）、Stall-Free Schedules | 2026-06-09 |
| [[wiki/ai/mimo-inference.md]] | MiMo-V2.5 推理系统：Hybrid SWA、SWA-aware KVCache 管理（双池/layerwise prefetch/prefix cache tree）、GCache 分布式缓存、调度优化、多模态优化 | 2026-06-09 |

## People

| Page | Summary | Updated |
|------|---------|---------|
| 猛猿（公众号：大猿搬砖简记） | 大模型计算加速系列作者，vLLM 源码解析、FlashAttention 等系列文章 | 2026-06-08 |
| 浙大×阿里云（Yuxi Chen 等） | Token Economics for LLM Agents 综述作者，计算机+经济学交叉研究 | 2026-06-08 |

## Tools

| Page | Summary | Updated |
|------|---------|---------|
| [[wiki/ai/vllm.md]] | vLLM：高性能 LLM 推理与服务引擎 | 2026-06-09 |
| [[wiki/tools/codex.md]] | OpenAI Codex CLI：AGENTS.md、Skills、MCP、Automations、Prompt 四要素 | 2026-06-09 |

## Questions

| Page | Summary | Updated |
|------|---------|---------|
| — | — | — |

## Sources

| Page | Summary | Updated |
|------|---------|---------|
| [[raw/articles/图解大模型计算加速系列：vLLM源码解析1，整体架构.md]] | vLLM 源码解析第 1 篇：整体架构、LLMEngine、Scheduler、内存预分配 | 2026-06-08 |
| [[raw/articles/图解大模型计算加速系列之：vLLM核心技术PagedAttention原理.md]] | PagedAttention 原理详解：虚拟内存类比、Block 管理、Copy-on-Write、调度抢占 | 2026-06-08 |
| [[raw/articles/图解大模型计算加速系列：vLLM源码解析2，调度器策略(Scheduler).md]] | vLLM Scheduler 源码解析：SequenceGroup、三队列调度流程、can_allocate/can_append_slot、抢占策略 | 2026-06-08 |
| [[raw/articles/图解大模型计算加速系列：vLLM源码解析3，块管理器BlockManager（上篇）.md]] | vLLM BlockManager 源码解析：UncachedBlockAllocator、物理块/逻辑块结构、Prefill/Decode 分配 | 2026-06-09 |
| [[raw/articles/图解大模型计算加速系列：vLLM源码解析3，Prefix Caching.md]] | vLLM Prefix Caching 源码解析：CachedBlockAllocator、Hash 计算、Evictor 驱逐器、Decode 阶段复用 | 2026-06-09 |
| [[raw/articles/图解大模型计算加速系列：分离式推理架构1，从DistServe谈起.md]] | 分离式推理架构动机：TTFT/TPOT 权衡、DistServe 实验、并行策略选择 | 2026-06-09 |
| [[raw/articles/图解大模型计算加速系列：分离式推理架构2，模糊分离与合并边界的chunked-prefills.md]] | Chunked Prefills：Orca selective batching、Sarathi-Serve stall-free schedules、与分离架构对比 | 2026-06-09 |
| [[raw/articles/Xiaomi MiMo, Explore and Love.md]] | 小米 MiMo-V2.5 推理系统工程实践：Hybrid SWA、KVCache 管理、GCache、调度、多模态优化 | 2026-06-09 |
| [[raw/articles/把 Codex 用到极致 ！OpenAI 官方最佳实践完整解读.md]] | OpenAI Codex CLI 官方最佳实践：六支柱、AGENTS.md、Skills、Automations | 2026-06-09 |
| [[raw/articles/30分钟掌握Codex的97%功能(完整教程).md]] | Codex CLI 完整教程：14 步从空白文件夹到完整 AI 工作流 | 2026-06-09 |
| [[raw/articles/CUDA Graphs.md]] | vLLM V1 CUDA Graphs：五种模式、CudagraphDispatcher、Attention 后端兼容性 | 2026-06-09 |
| [[raw/articles/Paged Attention.md]] | PagedAttention CUDA kernel 实现：线程组织、内存布局、Q/K/V 计算流程 | 2026-06-09 |
| [[raw/articles/entrypoints.md]] | ChatGPT 对话整理：vLLM entrypoints、Python GIL、V1 多进程架构 | 2026-06-08 |
| [[raw/papers/2605.09104v1.pdf]] | Token Economics for LLM Agents 综述论文（62 页，浙大×阿里云） | 2026-06-08 |
| [知乎：机器之心解读](https://zhuanlan.zhihu.com/p/2045874498256238511) | 首次系统定义 Token 经济学，四维框架解读 | 2026-06-08 |
