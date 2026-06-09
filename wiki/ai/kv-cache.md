# KV Cache

KV Cache（Key-Value Cache）是大模型自回归推理中的关键优化技术。在生成每个新 token 时，需要关注之前所有 token 的 Key 和 Value，KV Cache 将已计算过的 KV 值缓存下来，避免重复计算。

---

## 推理两阶段：Prefill 与 Decode

![[raw/assets/paged-attn-01-prefill-decode.jpg]]
*LLM 推理的两个阶段：Prefill（批量处理 prompt）和 Decode（逐 token 生成 response）*

### Prefill（预填充）

- 将整段 prompt 喂给模型做 forward 计算
- 将 prompt 过 $W_k, W_v$ 后得到的 KV 值保存到 cache_k 和 cache_v 中
- 后续 decode 阶段无需对 prompt token 重复计算 KV 值
- **特点**：可并行处理整个 prompt，计算效率高

### Decode（生成）

- 逐 token 生成 response
- 每生成一个 token，将其 KV 值追加到 cache 中
- **特点**：逐一生成，无法像 prefill 那样并行，因此耗时通常更大

## 核心问题

KV Cache 是大模型推理中最大的显存开销之一（在 13B 模型 + A100 40GB 场景下，KV Cache 可占显存 30%+）。核心挑战：

| 问题 | 说明 |
|------|------|
| **显存占用大** | 随序列长度和并发请求数增长，KV Cache 线性增长 |
| **长度不可预知** | 输出序列长度无法提前确定，难以精确分配存储空间 |
| **碎片化严重** | 传统按 max_seq_len 预分配连续空间，产生预留/内部/外部碎片 |

## 碎片化问题详解

传统分配按 `(batch_size, max_seq_len)` 为每个请求预分配连续空间，产生三种碎片：

- **预留碎片**：Decode 阶段预留的空间，可能最终不会全部使用
- **内部碎片**：序列结束后仍未使用的预留空间
- **外部碎片**：物理显存中不连续的空闲块，总量够但无法分配给新请求

解决碎片化 → [[wiki/ai/paged-attention.md|PagedAttention]]

## 显存占用计算

### 单个 block 大小

```
cache_block_size = block_size × num_heads × head_size × num_layers × dtype_size × 2
```

- `block_size`：每个 block 的 token 槽位数（vLLM 默认 16）
- `dtype_size`：精度对应字节数（fp16 = 2, fp32 = 4）
- `× 2`：Key 和 Value 各一份

### 可用 block 总数

```
可用 KV Cache 显存 = GPU 总显存 - 模型参数 - 推理中间数据
总 block 数 = 可用 KV Cache 显存 / cache_block_size
```

详见 [[wiki/ai/vllm.md|vLLM 内存预分配机制]]。

## 在 vLLM 中的管理方式

vLLM 通过 [[wiki/ai/paged-attention.md|PagedAttention]] 将 KV Cache 分成物理块管理，按需动态分配，避免碎片化。GPU 显存不足时可将 block swap 到 CPU。

## 相关概念

- [[wiki/ai/paged-attention.md|PagedAttention]] — KV Cache 的分页管理方案
- [[wiki/ai/vllm.md|vLLM]] — 实现了高效 KV Cache 管理的推理引擎
- [[wiki/ai/disaggregated-inference.md|分离式推理架构]] — Prefill/Decode 分离优化，与 KV Cache 的 compute-bound/memory-bound 特性直接相关
- [[wiki/ai/mimo-inference.md|MiMo 推理系统]] — Hybrid SWA 将 KVCache 存储压缩至 ~1/7 的工程实践

## 来源

- [[raw/articles/图解大模型计算加速系列之：vLLM核心技术PagedAttention原理.md]] — Prefill/Decode 阶段、碎片化问题
- [[raw/articles/图解大模型计算加速系列：vLLM源码解析1，整体架构.md]] — Block 大小计算、预分配机制

## 待补充

- [uncertain] 不同精度（fp16/fp32/int8）下的显存占用对比
- [uncertain] MQA/GQA 对 KV Cache 大小的影响
- [uncertain] KV Cache 量化（KV Cache Quantization）技术
