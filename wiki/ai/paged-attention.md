# PagedAttention

PagedAttention 是 vLLM 的核心技术，借鉴操作系统虚拟内存的分页管理思想，将 LLM 推理中的 KV Cache 分成固定大小的物理块（block）来管理，解决了传统 KV Cache 连续分配导致的显存碎片和浪费问题。

---

## 要解决的问题：传统 KV Cache 的碎片化

传统推理框架为每个请求按 `(batch_size, max_seq_len)` 预分配连续存储空间。由于输出序列长度无法预知，这种方式产生三类碎片：

| 碎片类型 | 说明 |
|----------|------|
| **预留碎片**（Reservation Fragment） | Decode 阶段预留但未确定是否使用的空间 |
| **内部碎片**（Internal Fragment） | 序列结束后仍未使用的预留空间 |
| **外部碎片**（External Fragment） | 物理显存中不连续的空闲块，总量够但无法分配给新请求 |

![[raw/assets/paged-attn-02-fragmentation.jpg]]
*传统分配方式：3 条请求按 max_seq_len=8 分配连续空间，产生大量碎片*

核心矛盾：**分配方式太「静态」——为什么不能「用多少占多少」？**

## 核心类比：操作系统虚拟内存分页

| OS 概念 | PagedAttention 对应 |
|---------|---------------------|
| 进程（Process） | 请求（Request） |
| 虚拟内存（Virtual Memory） | 逻辑 KV Blocks |
| 页表（Page Table） | Block Table（逻辑块→物理块映射） |
| 物理内存（Physical Memory） | 物理 KV Blocks（GPU 显存上） |
| 页（Page） | Block（默认 block_size = 16 tokens） |

**关键思想**：每个 request 认为自己在连续存储空间上操作（逻辑块连续），实际物理块可以不连续分布。Block Table 负责映射。

## 运作流程

### 单个请求

![[raw/assets/paged-attn-03-pa-single-request.jpg]]
*PagedAttention 处理单个请求的完整流程（以 prompt "Four score and seven years ago our" 为例）*

**Prefill 阶段：**
1. 按 block_size 将 prompt 划分为逻辑块（Logical KV Blocks）
2. 通过 Block Table 映射到物理块（Physical KV Blocks）
3. 计算 prompt 的 KV 值并填入物理块

**Decode 阶段（逐 token 生成）：**
1. 使用逻辑块（形式上连续）计算 attention，vLLM 通过 Block Table 从实际物理块取数据
2. 新 token 的 KV 值填入当前逻辑块；块满则开辟新逻辑块+物理块
3. 更新 Block Table 的映射和 filled 计数

### 多个请求

![[raw/assets/paged-attn-04-pa-multi-request.jpg]]
*多请求并发：各请求的逻辑块独立，物理块共享同一池，按需动态分配*

## Copy-on-Write 机制

### Parallel Sampling 场景

![[raw/assets/paged-attn-05-copy-on-write.jpg]]
*两个共享相同 prompt 的 Sample：Prefill 阶段共享物理块（ref count=2），Decode 阶段生成不同 token 时触发 Copy-on-Write*

- **共享阶段**：相同 prompt 的 KV 值只需存一份，多个逻辑块指向同一物理块，用 `ref count` 计数引用
- **分裂时刻**：当不同 Sample 生成不同 token 时，触发 Copy-on-Write——复制物理块，各自独立修改
- **核心思想**：能复用则复用，无法复用时再开辟新空间

### Beam Search 场景

![[raw/assets/paged-attn-06-beam-search.jpg]]
*Beam Search：被淘汰的 beam 候选对应的逻辑块和物理块可立即释放*

- 每个 timestep 选出 top-k token，被淘汰的 candidate 及其历史 block 可立即释放
- 从当前时刻向左回溯，淘汰路径上不再需要的 block 逐级释放
- Prompt 对应的 block 0 被所有 beam 序列共享，不会被释放

## 调度与抢占

### 调度原则

| 原则 | 说明 |
|------|------|
| **FCFS**（先来先服务） | 优先处理最早到达的请求 |
| **后来先抢占**（Preemption） | GPU 资源不足时，暂停最后到达的请求 |

### 被抢占请求的处理

**Swapping（交换策略）**：
- 被抢占请求的所有 KV block 从 GPU swap 到 CPU（all-or-nothing 策略，不部分释放）
- GPU 资源充足时从 CPU 重载回来继续推理
- Swap 期间暂停处理新请求

**Recomputation（重计算策略）**：
- 对部分场景（如 parallel sampling 中 n=1 的任务），直接丢弃 KV Cache
- 将请求重新放入 waiting 队列，后续从 prefill 阶段重新开始

## 分布式管理

![[raw/assets/paged-attn-07-distributed.jpg]]
*分布式场景：中央 Scheduler 管理 Block Table 并广播到各卡*

- 中央 Scheduler 计算和管理每张卡上的 Block Table
- Block Table 广播到各 Worker，每张卡的 CacheEngine 管理本卡的 KV block
- 张量并行（Tensor Parallelism）下，各卡输入相同、Block Table 相同，但各卡负责不同 head 的 KV Cache

## CUDA Kernel 实现细节

以下内容基于 vLLM 官方历史文档（`csrc/attention/attention_kernels.cu`），描述 PagedAttention 的 GPU kernel 实现。**注意：此文档描述的是历史实现，不代表 vLLM 当前代码**。

### GPU 线程层次

PagedAttention kernel 的线程组织结构：

| 层次 | 大小 | 职责 |
|------|:----:|------|
| **Grid** | `(num_heads, num_seqs, max_num_partitions)` | 每个线程块处理一个 head × 一个序列 × 一个 partition |
| **Thread Block** | `NUM_THREADS`（如 128） | 处理一个 query token 与整个 context 的计算，共享 shared memory |
| **Warp** | 32（`WARP_SIZE`） | 每个 warp 处理一个 query token 与一个 block 的 key tokens |
| **Thread Group** | `THREAD_GROUP_SIZE`（如 2） | 最小计算单元，一组线程共同处理一个 query token 和一个 key token |

### 核心概念

- **Vec**：一组一起读取和计算的元素。Q/K 的 `VEC_SIZE` 使每个 thread group 每次读取 16 字节；V 的 `V_VEC_SIZE` 使每个线程每次读取 16 字节
- **Block**：KV Cache 按 block 组织，每个 block 存储 `BLOCK_SIZE`（如 16）个 token 在一个 head 的数据
- **x**：一个 thread group 处理的元素总数。例如 thread group 2 线程 + head size 128 → x=64 每线程

### 计算流程

```
Query 读取 → Key 读取 → QK 点积 → Softmax → Value 读取 → Logits×V 点积 → 输出
```

#### 1. Query

每个 thread group 读取一个 query token 的数据到 shared memory `q_vecs`。相邻线程读取相邻内存，实现 memory coalescing。

```
q_ptr → [vec0, vec1, ..., vec31]  （HEAD_SIZE=128, VEC_SIZE=4 → 32 vecs）
          thread 0 读偶数 vec，thread 1 读奇数 vec
```

#### 2. Key

每个 thread group 在多次迭代中处理多个 key token，从 `k_cache` 中按 block 读取到寄存器 `k_vecs`。

```
k_ptr = k_cache + physical_block_number * kv_block_stride
                  + kv_head_idx * kv_head_stride
                  + physical_block_offset * x
```

每个 warp 处理多个 block 的 key tokens，4 个 warp 和 6 个 block 时：warp 0 处理第 0、4 块，warp 1 处理第 1、5 块，以此类推。

#### 3. QK 点积

```cpp
q_vecs = ...  // 预读 query（一次）
for (遍历不同 key blocks) {
    k_ptr = ...
    for (遍历 block 内 key vecs) {
        k_vecs[i] = ...
    }
    float qk = scale * Qk_dot(q_vecs, k_vecs)  // 跨 thread group 归约
}
```

`Qk_dot` 内部做跨 thread group 的归约，返回完整 query×key 的点积结果（而非部分）。

#### 4. Softmax

两步归约：

1. **qk_max**：先在每个 warp 内归约（`WARP_SIZE/2 → THREAD_GROUP_SIZE`），再跨 warp 归约，得到全局最大值
2. **exp_sum**：用 `logits[i] = exp(qk - qk_max)` 转换后求和，再跨 thread block 归约
3. 最终 `logits[i] *= 1 / (exp_sum + ε)` 得到归一化 softmax

#### 5. Value × Softmax

Value 没有 thread group 概念。每个线程读取 `V_VEC_SIZE` 个 value 元素（来自同一列 = 同一 token），与对应的 `logits_vec` 点积，累加到 `accs`。

```
for (遍历不同 value blocks) {
    logits_vec = ...  // 从 softmax 结果中读 V_VEC_SIZE 个
    for (遍历不同 head 位置) {
        v_vec = ...   // 读 value
        accs[i] += dot(logits_vec, v_vec)
    }
}
```

#### 6. 输出

先在 warp 内归约 `accs`，再跨 warp 归约（通过 shared memory 中转），最终写入 global memory。

### 数据流向总结

```
Global Memory:
  q_cache ──→ q_vecs (shared) ──┐
                                  ├→ QK dot → logits (shared) → Softmax
  k_cache ──→ k_vecs (register) ─┘                                  │
                                                                     ▼
  v_cache ──→ v_vecs (register) ──→ V×logits dot → accs (register) → out (global)
```

- **Query** 用 shared memory（多线程多次访问）
- **Key/Value** 用寄存器（单线程单次访问）
- **Softmax logits** 用 shared memory（跨线程块共享）

## 与 vLLM 架构的关系

PagedAttention 是 vLLM 整个架构的基础：
- [[wiki/ai/vllm.md|vLLM Scheduler]] 中的 BlockSpaceManager / BlockAllocator 管理 block ID
- Worker 中的 CacheEngine 根据 Block Table 管理物理块的实际数据
- ModelRunner 中的注意力计算逻辑适配分块访问

## 相关概念

- [[wiki/ai/vllm.md|vLLM]] — 使用 PagedAttention 的推理引擎
- [[wiki/ai/kv-cache.md|KV Cache]] — PagedAttention 管理的对象

## 来源

- [[raw/articles/图解大模型计算加速系列之：vLLM核心技术PagedAttention原理.md]] — 本页主要来源
- [[raw/articles/图解大模型计算加速系列：vLLM源码解析1，整体架构.md]] — vLLM 架构补充
- [[raw/articles/Paged Attention.md]] — PagedAttention CUDA kernel 实现细节（vLLM 官方历史文档）
- vLLM 论文：Efficient Memory Management for Large Language Model Serving (arxiv 2309.06180)

## 待补充

- [uncertain] PagedAttention 与 FlashAttention 的关系和区别
- [uncertain] Block Table 的具体数据结构实现
- [uncertain] Prefix Caching 的详细机制
