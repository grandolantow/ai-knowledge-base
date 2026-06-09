# Wiki Log

操作日志，记录每次对 wiki 的变更。**最新的记录在最前面。**

---

## [2026-06-09] ingest | Codex CLI + CUDA Graphs + PagedAttention Kernel + 归档

**来源：** 4 篇 raw/articles + 1 篇 raw/inbox 归档

- 新建 `wiki/tools/codex.md` — OpenAI Codex CLI 使用指南
  - 合并两篇文章（官方最佳实践 + 14 步完整教程）
  - 覆盖：六支柱、Prompt 四要素、AGENTS.md、配置文件、MCP、Skills、Automations、Session 管理、八个常见错误
- 更新 `wiki/ai/vllm.md` — 新增 CUDA Graphs 章节
  - 五种 CUDAGraphMode（NONE/PIECEWISE/FULL/FULL_DECODE_ONLY/FULL_AND_PIECEWISE）
  - CudagraphDispatcher 中心控制器和 BatchDescriptor dispatch key
  - 嵌套 Wrapper 设计（FULL 外层 + PIECEWISE 内层）
  - Attention 后端兼容性级别（ALWAYS/UNIFORM_BATCH/UNIFORM_SINGLE_TOKEN_DECODE/NEVER）
  - 更新待补充清单，标记 CUDA Graphs 已完成
  - 更新来源，添加 CUDA Graphs 和 Paged Attention 文档
- 更新 `wiki/ai/paged-attention.md` — 新增 CUDA Kernel 实现细节
  - GPU 线程层次（Grid/Thread Block/Warp/Thread Group）
  - 完整计算流程：Query → Key → QK → Softmax → Value → LV → Output
  - 内存使用策略（shared memory vs register vs global memory）
  - 添加来源链接
- 归档 `raw/inbox/entrypoints.md` → `raw/articles/entrypoints.md`
- 更新 `wiki/index.md` — Tools +1（codex）、Concepts 更新摘要、Sources +5

## [2026-06-09] ingest | MiMo-V2.5 推理系统工程实践

**来源：** [[raw/articles/Xiaomi MiMo, Explore and Love.md]]（从 `raw/inbox/` 归档至 `raw/articles/`）

- 新建 `wiki/ai/mimo-inference.md` — MiMo-V2.5 推理系统完整知识页
  - 覆盖：Hybrid SWA 架构（Full/SWA 交错层，~7× 计算+存储压缩）
  - 覆盖：SWA-aware KVCache 管理（双池设计、layerwise prefetch、SWA-aware prefix cache tree、分布式一致性）
  - 覆盖：GCache 分布式缓存基础设施（一致性哈希、RDMA、GPU 机器共部署、零额外存储成本）
  - 覆盖：调度优化（KVCache 亲和性路由、缓存感知 TTFT 优先级）
  - 覆盖：Prefill 优化（EP 并行度、length bucketing、MoE 均衡、NUMA 冲突）
  - 覆盖：Decode 优化（SWA KVCache ~5× 容量、MTP 加速 0-128 token 2.3×）
  - 覆盖：多模态优化（EPD 分离、Encoder 吞吐翻倍、并行视频解码 156s→23s）
- 更新 `wiki/ai/kv-cache.md` — 添加 MiMo Hybrid SWA 相关概念链接
- 更新 `wiki/ai/disaggregated-inference.md` — 添加 MiMo PD 分离生产实践链接
- 下载 8 张关键图片到 `raw/assets/`，嵌入 8 张
- 更新 `wiki/index.md` — Concepts +1、Sources +1

## [2026-06-09] ingest | vLLM BlockManager + Prefix Caching + 分离式推理架构（4 篇）

**来源：** 4 篇 raw/articles 新增文章

- 更新 `wiki/ai/vllm.md` — 新增 BlockManager + Prefix Caching 两大章节
  - 新增：BlockManager 结构（两种 BlockAllocator、block_tables）
  - 新增：物理块/逻辑块结构详解（PhysicalTokenBlock / LogicalTokenBlock）
  - 新增：UncachedBlockAllocator 的 prefill 分配和 decode 分配（含 Copy-on-Write）
  - 新增：Prefix Caching（CachedBlockAllocator）— hash 计算、Evictor 驱逐器、prefill/decode 阶段复用
  - 更新待补充清单，标记 BlockManager 和 Prefix Caching 已完成
  - 更新来源，添加 4 篇新文章链接
- 新建 `wiki/ai/disaggregated-inference.md` — 分离式推理架构完整知识页
  - 覆盖：TTFT/TPOT 权衡、DistServe 核心实验（分离 vs 合并 goodput 对比）
  - 覆盖：分离后三个独立优化方向（算力/存储、batching、并行策略）
  - 覆盖：Batching 演进（传统 → Orca iteration-level + selective batching → Sarathi-Serve chunked prefills）
  - 覆盖：Stall-free schedules、三种架构（合并/混合/分离）对比
  - 覆盖：Chunked Prefills 潜在不足（MFU 最大化、长序列处理、tile-quantization）
- 下载 17 张图片到 `raw/assets/`，嵌入 12 张
- 更新 `wiki/index.md` — Concepts +1（disaggregated-inference）、Sources +4

## [2026-06-08] ingest | vLLM entrypoints + V1 多进程架构

**来源：** [[raw/inbox/entrypoints.md]]

- 更新 `wiki/ai/vllm.md` — 新增 V1 多进程架构部分
  - 新增：Python GIL 机制解释（GIL 卡什么、卡不住什么）
  - 新增：CPU-GPU 重叠（overlap）原理，串行 vs 并行对比图
  - 新增：V1 进程拆分（API Server / EngineCore / GPU Worker / Tokenizer 各自独立进程）
  - 已有覆盖的 entrypoints（LLM class / API Server）未重复添加

## [2026-06-08] update | 扩展 Token Economics 宏观层详解

- 更新 `wiki/ai/token-economics.md` — 宏观层（Agent 生态）从概要扩展为完整详解
  - 新增：生态系统层统一优化目标（TCE = Cprod + Cdelay + Ctxn + Ccomp）
  - 新增：生产者-消费者交互详解（拥堵外部性、拥堵定价实践、QoS 分层、Prompt 缓存经济学）
  - 新增：生产者-生产者竞争详解（成本竞争、开源可信外部选项、生态锁定与互补资产）
  - 新增：监管者-市场交互（绿色 Token 经济学、访问公平分配）
  - 新增：动态生态调节反馈循环（杰文斯悖论、市场重构交替性、监管内生响应）
  - 补充来源：论文 Section 5.1-5.5 具体数据（DeepSeek-V3 1/20 价格、Anthropic 10% 缓存计费、OpenAI 50% 折扣等）

## [2026-06-08] ingest | vLLM Scheduler 源码解析

**来源：** [[raw/articles/图解大模型计算加速系列：vLLM源码解析2，调度器策略(Scheduler).md]]

- 更新 `wiki/ai/vllm.md` — Scheduler 部分从概要升级为完整详解
  - 新增：SequenceGroup 结构与生命周期（seq 状态机、get_max_num_running_seqs）
  - 新增：调度器内部结构（三队列 deque、Policy、BlockManager 关系）
  - 新增：完整调度流程（分支1: waiting→prefill / 分支2: running+swapped→decode）
  - 新增：`_passed_delay` 调度间隔阈值机制
  - 新增：`can_allocate` prefill 分配判断（OK/LATER/NEVER + 水位线）
  - 新增：`can_append_slot` decode 分配判断
  - 新增：抢占策略细节（Swap vs Recomputation 选择逻辑）
  - 新增：Continuous Batching 实现原理（iteration-level scheduling）
  - 下载 7 张图片到 `raw/assets/`，嵌入 5 张（seq_group 生命周期、调度器结构、流程图、can_allocate、can_append_slot、preempt）
  - 更新待补充清单，标记 Scheduler 已完成
- 更新 `wiki/index.md` — 更新 Concepts 摘要、Sources +1

## [2026-06-08] ingest | PagedAttention 原理详解

**来源：** [[raw/articles/图解大模型计算加速系列之：vLLM核心技术PagedAttention原理.md]]

- 更新 `wiki/ai/paged-attention.md` — 从占位页升级为完整知识页
  - 新增：传统 KV Cache 碎片化问题（预留/内部/外部碎片）
  - 新增：OS 虚拟内存分页类比（进程↔请求、虚拟内存↔逻辑块、页表↔Block Table）
  - 新增：PagedAttention 运作流程（单请求/多请求）
  - 新增：Copy-on-Write 机制（Parallel Sampling、Beam Search）
  - 新增：调度与抢占（FCFS、Swapping、Recomputation）
  - 新增：分布式管理（张量并行下的 Block Table 广播）
  - 下载 7 张关键图片到 `raw/assets/`，嵌入 5 张（碎片化、单请求流程、多请求、Copy-on-Write、Beam Search、分布式）
- 更新 `wiki/ai/kv-cache.md` — 从占位页升级为完整知识页
  - 新增：Prefill/Decode 两阶段详解
  - 新增：碎片化问题详解
  - 新增：显存占用计算公式
- 更新 `wiki/index.md` — 更新 Concepts 摘要、Sources +1

## [2026-06-08] ingest | Token Economics for LLM Agents 综述

**来源：** [[raw/papers/2605.09104v1.pdf]] + [知乎解读（机器之心）](https://zhuanlan.zhihu.com/p/2045874498256238511)

- 新建 `wiki/ai/token-economics.md` — Token 经济学完整知识页
  - 以知乎文章为骨架，论文补充数学框架和技术细节
  - 覆盖：Token 三重属性、CES 生产函数、成本函数、统一优化目标、三大研究范式
  - 覆盖：四维分析框架（微观/中观/宏观/安全）的经济类比与技术映射
  - 覆盖：五大演进趋势（T1-T6）和五大前沿机会（O1-O5）
- 更新 `wiki/index.md` — Concepts +1、People +1、Sources +2

## [2026-06-08] ingest | vLLM 源码解析第 1 篇：整体架构

**来源：** [[raw/articles/图解大模型计算加速系列：vLLM源码解析1，整体架构.md]]

- 新建 `wiki/ai/vllm.md` — vLLM 推理引擎整体架构（LLMEngine、Scheduler、Workers、内存预分配、调度策略）
- 新建 `wiki/ai/paged-attention.md` — PagedAttention 占位页（原文提及但未深入）
- 新建 `wiki/ai/kv-cache.md` — KV Cache 占位页（原文提及但未深入）
- 更新 `wiki/index.md` — 登记 Concepts、People、Tools、Sources 四个区块

## [2026-06-08] update | Added Quick Start and Skill Installation to README

- Updated `README.md` — 新增「Quick Start」操作手册和「Skill 安装说明」区块
- 覆盖：环境依赖清单、7 步安装流程、skill 内置/重装说明、`.agents/skills/` 与 `.claude/skills/` 的区别

## [2026-06-08] add | Created detailed usage guide

- Created `wiki/guide.md` — 完整使用说明（目录详解、工作流详解、最佳实践、FAQ）
- Updated `wiki/index.md` — 登记 guide.md

## [2026-06-08] init | Created local AI knowledge base

- Initialized `raw/` and `wiki/` directory structure
- Created project-level `CLAUDE.md` with agent rules
- Created reusable prompts (`ingest.md`, `query.md`, `lint.md`)
- Created initial `wiki/index.md` and `wiki/log.md`
- Created `.gitignore` and `README.md`
