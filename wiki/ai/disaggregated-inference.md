# 分离式推理架构（Disaggregated Inference）

LLM 推理包含 Prefill（compute-bound）和 Decode（memory-bound）两个阶段。传统合并式架构中，二者共享同一组 GPU，导致 TTFT 和 TPOT 互相牵制。分离式架构将两者拆到不同 GPU 实例上独立运行，让算力和存储各自优化。更进一步的，chunked-prefills 策略在不完全分离的情况下，通过将 prefill 切块与 decode 混合组成 batch，也能显著改善两者兼顾问题。

---

## 为什么需要分离

### 两个性能指标

| 指标 | 全称 | 含义 |
|------|------|------|
| **TTFT** | Time To First Token | Prefill 阶段产出第一个 token 的时间 |
| **TPOT** | Time Per Output Token | Decode 阶段产出每个后续 token 的时间 |

实践中分别设置 P90 TTFT SLO 和 P90 TPOT SLO 作为系统性能达标线。

![[raw/assets/disagg-01-pd-stages.jpg]]
*LLM 推理的 Prefill/Decode 两阶段*

### 合并架构的 TTFT-TPOT 权衡

在合并式架构（如 vLLM）中，GPU 同一时刻要么做 prefill 要么做 decode：

- **Prefill 优先**（如 vLLM 默认策略）→ 照顾 TTFT，但 decode 被暂停，TPOT 恶化
- **Decode 优先**（如 FasterTransformer）→ 照顾 TPOT，但 prefill 被暂停，TTFT 恶化
- **混合调度**（如 Orca selective batching）→ 改善但不能完全消除权衡

**根本原因**：prefill 是 compute-bound（算力瓶颈），decode 是 memory-bound（带宽瓶颈），两者对硬件的需求方向不同。

### 分离架构的核心实验（DistServe）

![[raw/assets/disagg-03-experiment.jpg]]
*合并 vs 分离的 goodput 对比（13B LLM, A100 80G）*

实验设置：P90 TTFT SLO = 0.4s，P90 TPOT SLO = 0.04s

| 架构 | Goodput（reqs/s） |
|------|:-----------------:|
| 合并式（PD 共享 1 卡） | 1.6 |
| 纯 Prefill（1 卡） | 5.6 |
| 纯 Decode（1 卡） | 10.0 |
| 分离式（2 卡 prefill + 1 卡 decode） | 3.3（等效单卡） |

**结论**：分离式架构的等效单卡 goodput 是合并式的 **2.1 倍**。乍看分离更耗卡，实际优化得当更省钱。

## DistServe：分离式推理架构

![[raw/assets/disagg-02-arch.jpg]]
*DistServe 架构：Prefill Instance 与 Decode Instance 分离，通过 KV Cache 传输连接*

### 核心设计

| 组件 | 职责 |
|------|------|
| **Prefill Instance** | 包含完整模型，专门处理 prefill，计算完毕后将 KV Cache 传给 Decode Instance |
| **Decode Instance** | 包含完整模型，专门处理 decode，持续接收 KV Cache 并生成 token |

### 分离后的三个独立优化方向

#### 1. 算力与存储的独立优化

| 阶段 | 特性 | 优化方向 |
|------|------|----------|
| Prefill | **Compute-bound** | 使用高算力 GPU |
| Decode | **Memory-bound** | 使用高带宽、大显存 GPU |

#### 2. Batching 策略的独立优化

![[raw/assets/disagg-04-batching.jpg]]
*不同 batch size 下 prefill/decode 的吞吐量对比*

- **Prefill**：batch size 增大时吞吐增长趋于平缓（算力已饱和）
- **Decode**：batch size 增大时吞吐线性增长（memory-bound，增大 batch 提升计算强度）

分离后可分别为两者选择最优 batch size。

#### 3. 并行策略的独立优化

**Prefill 阶段对并行策略的倾向性**：

| 条件 | 最优策略 | 原因 |
|------|----------|------|
| 请求速率低 | TP | 充分利用单卡算力 |
| 请求速率高 | PP | 流水线并行吞吐更高 |

**Decode 阶段**：PP 提供更高吞吐，TP 提供更低延迟。

DistServe 使用网格式搜索 + 二分法模拟实验（simulator）为 prefill/decode 分别找到满足 SLO 的最佳 `(tp, pp)` 组合，然后根据流量确定 dp（实例数）。

## Batching 演进：从传统到混合

### 传统 Batching（FasterTransformer）

![[raw/assets/chunked-pf-01-traditional.jpg]]
*传统 batching：整个 batch 一起行动，x2 已完成但仍占资源*

**Request-Level Schedule**：batch 中所有请求必须一起行动，先完成的请求不能释放资源。

缺陷：
1. 牺牲 TTFT 保全 TPOT（prefill 被暂停）
2. 牺牲吞吐降低延迟
3. 增大 PP 并行气泡

### Orca：Iteration-Level Schedule + Selective Batching

![[raw/assets/chunked-pf-02-iter-sched.jpg]]
*Iteration-Level Schedule：每次迭代后检查完成情况，及时替换*

**Iteration-Level Schedule**：每次迭代后检查 batch 中是否有请求完成，及时移除完成请求、加入新请求。vLLM 的 continuous batching 即基于此。

**Selective Batching**：让 prefill 和 decode 请求在同一个 batch 中混合计算：

| 计算环节 | 特性 | 合并策略 |
|----------|------|----------|
| Linear（preproj/postproj/FFN） | 需读模型权重，与序列长度无关 | **所有 token 展平成一行**计算 |
| Attention | 不读权重，各序列 mask 不同 | **按序列拆分**独立计算 |

![[raw/assets/chunked-pf-03-sel-batch.jpg]]
*Selective Batching：非 attention 部分 token 展平，attention 部分按序列拆分*

## Sarathi-Serve：Chunked Prefills

### 为什么有了 Selective Batching 还需要 Chunked Prefills

Selective Batching 的 batch 组成是随机的：

- batch 中 prefill 请求多/长 → compute-bound，decode 被挤压
- batch 中 decode 请求多 → memory-bound，算力浪费
- 随机 batch 在 PP 下产生三种气泡：
  - **PB1**：prefill 序列长度不一致
  - **PB2**：prefill 和 decode 计算时间差异
  - **PB3**：不同 decode 的 KV Cache 长度差异

### 核心思想

**固定 batch 的总 token 配额**（通过 profiling 确定），在每个 batch 内按比例分配 prefill 和 decode tokens：

1. 确定每个 batch 的最大 token 数（saturate GPU 的上限）
2. **Decode-maximal batching**：优先填入 decode tokens，剩余配额给 prefill
3. 将长 prefill **切成多个 chunk**，分批处理

![[raw/assets/chunked-pf-04-chunked-flow.jpg]]
*Chunked Prefills 运作流程：固定 chunk_size（如 512），优先 decode，剩余给 prefill chunk*

### Chunk Size 策略

| 策略 | 说明 |
|------|------|
| **固定** | 默认 512（profiling 得出能 saturate GPU 的值） |
| **动态** | 随着 prefill 迭代推进逐步减小 chunk_size，降低长序列对其他请求的影响 |

**重要细节**：
- KV Cache 按**完整 prefill 长度**预分配（不是按 chunk），所以后续迭代不用担心空间
- 每次调度中，prefill tokens 数量 = chunk_size - decode tokens 数量（decode 优先）

### Stall-Free Schedules

![[raw/assets/chunked-pf-05-stall-free.jpg]]
*四种框架的调度对比：Sarathi-Serve 实现了 prefill 和 decode 都不暂停*

| 框架 | Prefill | Decode | 策略 |
|------|---------|--------|------|
| vLLM | 优先 | 暂停 | Prefill 优先 |
| Orca | 混合 | 延长 | Selective Batching（长 prefill 拖慢 decode） |
| FasterTransformer | 暂停 | 优先 | Decode 优先 |
| **Sarathi-Serve** | **不暂停** | **不暂停** | Chunked Prefills + decode-maximal batching |

### Chunked Prefills 的额外开销

将 prefill 切成 chunk 会增加 IO（每个 chunk 需要读取前一个 chunk 的 KV Cache）：

| 影响 | 评估 |
|------|------|
| Attention 计算在总时长中占比 | 不高（prefill 主要是 GEMM 计算） |
| Chunk 切分导致的额外延迟 | 控制在 1.25 倍以内（chunk_size=512 时） |
| 对 TTFT 的轻微影响 | 可接受，因为换来了更好的 TPOT 和吞吐 |

## 三种架构对比

| 维度 | 合并式（vLLM） | Chunked Prefills（Sarathi-Serve） | 分离式（DistServe） |
|------|:---:|:---:|:---:|
| TTFT 与 TPOT | 权衡 | 兼顾 | 独立优化 |
| 硬件灵活性 | 低 | 低 | **高**（算力/存储独立选型） |
| 实现复杂度 | 低 | 中 | **高**（KV Cache 跨实例传输） |
| Prefill MFU | 中 | 较高（但未完全最大化） | **最高** |
| 长序列处理 | 一般 | 一般（动态 chunk 有帮助） | **更好** |
| 额外网络开销 | 无 | 无 | 有（KV Cache 传输） |

**Chunked Prefills 的潜在不足**：
1. 可能未完全最大化 prefill 的 MFU（tile-quantization effect：非 tile 整数倍的矩阵尺寸浪费算力）
2. 长序列持久占据 KV Cache 空间和计算资源
3. 动态 chunk_size 递减策略的调参尚无最优解

---

## 相关概念

- [[wiki/ai/vllm.md|vLLM]] — 合并式推理架构的代表
- [[wiki/ai/paged-attention.md|PagedAttention]] — KV Cache 分块管理，分离架构的基础
- [[wiki/ai/kv-cache.md|KV Cache]] — Prefill/Decode 两阶段的核心数据结构
- [[wiki/ai/mimo-inference.md|MiMo 推理系统]] — 小米 MiMo-V2.5 的 PD 分离 + EPD 三阶段分离生产实践

## 来源

- [[raw/articles/图解大模型计算加速系列：分离式推理架构1，从DistServe谈起.md]] — 分离架构动机、DistServe 实验、并行策略
- [[raw/articles/图解大模型计算加速系列：分离式推理架构2，模糊分离与合并边界的chunked-prefills.md]] — Chunked Prefills、Sarathi-Serve、与分离架构对比
- DistServe 论文：Disaggregating Prefill and Decoding for Goodput LLM Serving (arxiv 2401.09670)
- Sarathi-Serve 论文：Efficient LLM Serving with Stall-Free Batching (arxiv 2310.04273)
- Orca 论文：Orca: A Distributed Serving System for Transformer-Based Generative Models (arxiv 2203.05506)

## 待补充

- [uncertain] Mooncake（Kimi 的分离式推理系统）的实现细节
- [uncertain] vLLM V1 中 chunked-prefills 的具体实现
- [uncertain] Prefill-Decode 分离下的 KV Cache 传输优化（RDMA、共享存储等）
- [uncertain] 分离式架构下的负载均衡策略
