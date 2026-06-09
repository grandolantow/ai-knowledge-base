# vLLM

vLLM 是一个高性能 LLM 推理与服务引擎，核心特点是通过 PagedAttention 技术和动态调度策略优化 GPU 显存利用，提升推理吞吐量。代码呈现上非常干净，但逻辑复杂、环环嵌套，是一个耦合了工程调度和模型架构改进的巨大工程。

---

## 两种调用方式

vLLM 向用户提供了两种调用方法，底层共享同一个推理内核引擎 LLMEngine：

| 方式 | 类型 | 说明 |
|------|------|------|
| Offline Batched Inference | 同步，离线批处理 | 适合批量推理场景 |
| API Server (OpenAI-Compatible) | 异步，在线服务 | 适合部署为 API 服务，官方推荐 |

关键洞察：**即使是同步的离线批处理，底层 LLMEngine 也是按动态 batch 实现的**。表面上 batch_size 固定，实际在每个推理阶段（prefill 或 decode），batch_size 根据显存使用情况动态调整。

只要搞懂 LLMEngine，就能举一反三理解两种调用方式。

![[raw/assets/vllm-01-two-ways-to-call.jpg]]
*两种调用方式与 LLMEngine 的关系（来源：vLLM 2023 First Meetup）*

## LLMEngine 核心接口

LLMEngine 是 vLLM 的核心逻辑所在，关键函数：

| 函数 | 作用 |
|------|------|
| `add_request()` | 将请求包装成 SequenceGroup，加入 Scheduler 的 waiting 队列 |
| `abort_request()` | 终止推理中的请求（如客户端断开连接） |
| `step()` | 执行 1 次推理过程（1 个 prefill 算 1 次，每个 decode 各算 1 次） |

`add_request()` 和 `step()` 两个函数代码只有十几行，但背后是万行嵌套逻辑。

异步版本 `AsyncLLMEngine` 继承自 LLMEngine，将同步接口重写为异步形式。

## 整体架构

LLMEngine 分为两大部分：

### 1. Centralized Controller（调度器）

与 LLMEngine 同进程，运行在 CPU 上。

- **Scheduler**：在每个推理阶段，决定哪些数据送去做推理，并为它们分配 KV Cache 物理块 ID（注意：只分配 ID，不分配物理块本身）
- **BlockSpaceManager**：管理 BlockAllocator
- **BlockAllocator**：实际参与分配物理块，分为 GPU 和 CPU 两种类型
  - CPU 上的物理块用于 swap 策略：GPU 显存不足时，将后来请求的 KV Cache 卸载到 CPU，后续再加载回来

### 2. Distributed Workers

分布式系统，每个 Worker 对应一块 GPU。

- **Executor**（管控中心）：指定 Worker 管控方式，负责分布式环境初始化
  - `gpu_executor`：单卡
  - `ray_gpu_executor`：多卡（使用 Ray 分布式框架）
  - `cpu_executor`：CPU 推理（较少用）
- **Worker**（每个 GPU 一个）：管控两个核心实例
  - **CacheEngine**：管理 GPU/CPU 上 KV Cache 物理块的实际数据（Scheduler 只分配 ID，CacheEngine 根据 ID 管理真实数据）
  - **ModelRunner**：加载模型并执行推理，PagedAttention 的相关逻辑维护在此

```
LLMEngine
├── Scheduler (CPU)
│   └── BlockSpaceManager
│       ├── GPU BlockAllocator
│       └── CPU BlockAllocator
└── Executor
    └── Worker (per GPU)
        ├── CacheEngine (KV Cache 物理块数据管理)
        └── ModelRunner (模型加载 + 推理 + PagedAttention)
```

### V1 多进程架构

上面的架构是 vLLM V0 的「单进程多组件」模型。**vLLM V1 采用了多进程架构，核心目的是绕过 Python GIL，让 CPU 密集任务和 GPU 推理并行重叠。**

#### 为什么需要多进程：Python GIL

**GIL（Global Interpreter Lock）** 是 CPython 解释器里的一把全局锁：同一个 Python 进程内，同一时刻通常只允许一个线程执行 Python 字节码。

```
多线程（单进程）：                    多进程：
┌─────────────────────┐              ┌─────────┐ ┌─────────┐
│ 一个 Python 进程      │              │ 进程 A   │ │ 进程 B   │
│  ├── HTTP 线程  ──┐  │              │ 自己的GIL│ │ 自己的GIL│
│  ├── tokenizer ───┤  │              └─────────┘ └─────────┘
│  ├── scheduler ───┤抢│              CPU 核 1     CPU 核 2
│  └── GPU 提交 ────┘GIL│              ✅ 真正并行
│                     │
│   ❌ 轮流执行，非并行  │
└─────────────────────┘
```

GIL 卡住的是**一个进程里的 Python 字节码并行**。但它卡不住：
- 多个进程（每个进程有自己的 GIL）
- GPU 计算（CUDA kernel 不受 GIL 约束）
- C/CUDA 底层计算（可以释放 GIL）
- I/O 等待重叠（等待时释放 GIL）

#### CPU-GPU 重叠

vLLM 在线服务中，CPU 侧有很多工作不是 GPU 算矩阵：

| CPU 侧任务 | 说明 |
|-----------|------|
| HTTP 请求处理 | 接收和解析客户端请求 |
| Tokenization / Detokenization | 文本↔Token 互转 |
| Scheduler 调度 | 决定哪些请求参与本次推理 |
| 采样逻辑 | 从模型输出中选择 token |
| 状态管理 | 维护请求生命周期 |

**目标：CPU 侧任务和 GPU 侧推理尽量同时发生（重叠），而不是串行等待。**

```
不重叠（串行）：           重叠（并行）：
CPU: [准备A] [等] [准备B] [等]   CPU: [准备A] [准备B] [准备C]
GPU:    [等] [算A ]  [等] [算B]  GPU:    [算A ] [算B ] [算C ]
     ↑ 效率低                    ↑ 效率高
```

#### V1 的进程拆分

```
API Server 进程     → 处理 HTTP 请求
EngineCore 进程     → 调度请求、管理状态
GPU Worker 进程     → 提交 GPU 推理任务
Tokenizer 进程      → 文本和 token 转换
```

每个进程有独立的 GIL，可以被操作系统调度到不同 CPU 核上真正并行。CPU 处理请求、tokenize、detokenize 与 GPU forward 推理尽量同时发生，减少流水线中的空闲等待。

## 内存预分配机制

vLLM 在推理正式开始前，通过模拟实验决定 GPU/CPU 上可分配多少 KV Cache 物理块（`profile_num_available_blocks`）：

### 流程

![[raw/assets/vllm-04-profile-memory.jpg]]
*内存预分配 4 步流程：杜撰假数据 → 模拟推理 → 计算物理块数 → 预分配*

1. **杜撰假数据**：根据 `max_num_seqs`（默认 256）和 `max_num_batched_tokens`（默认 2048）构造模拟输入
2. **模拟一次前向推理**：计算不使用 KV Cache 时的显存占用
3. **计算可分配显存**：`分配给 KV Cache 的显存 = GPU 总显存 - 模型 + 中间数据占用`
4. **计算物理块总数**：`总物理块数 = KV Cache 显存 / 物理块大小`
5. **预分配**：创建 empty tensor 放到 GPU 上，完成显存预分配

### 物理块大小计算

```
block_size = 16（默认，每个块的槽位数）
cache_block_size = block_size × num_heads × head_size × num_layers × dtype_size × 2
```

CPU 上物理块数量同理计算，可用内存由用户传入参数决定（默认 4G），不需要模拟实验。

![[raw/assets/vllm-05-kv-cache-alloc.jpg]]
*KV Cache 预分配：创建 empty tensor 并放置到 GPU，shape 为 `(num_blocks, block_size * num_kv_heads * head_size)`*

### 实践提示

vLLM 初始化后显存占用会高于模型大小——这是预分配的结果。如果推理吞吐不及预期，可以检查日志中 waiting/running/swapped 队列的序列数量和 KV Cache 显存利用率，调整 `max_num_seqs`、`max_num_batched_tokens`、`block_size` 等参数。

## Scheduler 调度流程

![[raw/assets/vllm-06-scheduler-1.jpg]]
*调度器三队列（Waiting / Running / Swapped）流转总图*

### SequenceGroup：调度的基本单位

vLLM 内部将 1 个 prompt 视为 1 个 request，包装成 **SequenceGroup** 实例。这是因为存在「1 个 prompt → 多个 outputs」的场景（如 Parallel Sampling、Beam Search），需要对同一 prompt 下的所有序列集中管理。

![[raw/assets/vllm-sched-01-seq-group-lifecycle.jpg]]
*SequenceGroup 的生命周期：waiting → prefill → running →（可能被抢占→swapped）→ finish*

**关键假设**：一个 SequenceGroup 中的所有 seq 共享同一个 prompt。

每个 seq 有以下状态：

| 状态 | 说明 |
|------|------|
| `WAITING` | 在 waiting 队列中，未做过 prefill |
| `RUNNING` | 正在做推理 |
| `SWAPPED` | 被抢占，KV Block swap 到 CPU |
| `FINISHED_STOPPED` | 正常结束（遇到 `<eos>`） |
| `FINISHED_LENGTH_CAPPED` | 达到最大长度限制 |
| `FINISHED_ABORTED` | 被终止（如客户端断开） |
| `FINISHED_IGNORED` | Prompt 过长被跳过 |

### 调度器内部结构

![[raw/assets/vllm-sched-02-scheduler-structure.jpg]]
*调度器维护的核心属性*

| 属性 | 作用 |
|------|------|
| `waiting / running / swapped` | 三个双端队列（deque），分别存放等待、运行、被抢占的 seq_group |
| `policy` | FCFS 策略，按 arrival_time 排序 |
| `prev_time` | 上一次调度发起的时间点 |
| `prev_prompt` | 上次调度是否从 waiting 取了数据 |
| `last_prompt_latency` | 距离上次从 waiting 取数据的时间差（控制调度节奏） |
| `BlockManager` | 物理块管理器，维护 `BlockAllocator`（GPU/CPU）和 `block_tables`（每个 seq 的物理块列表） |

**BlockManager 只负责管理和分配物理块，逻辑块维护在每个 Sequence 实例中。** 逻辑块→物理块的映射关系通过 seq_id 从 `block_tables` 查找。

### 整体调度流程

![[raw/assets/vllm-sched-03-flow.jpg]]
*调度器 `_schedule()` 核心流程图*

**核心规则：在 1 次 step 中，所有 seq_group 要么全部做 prefill，要么全部做 decode。**

#### 分支 1：Swapped 为空 → 尝试调度 Waiting

```
if swapped 队列为空:
    while waiting 队列非空 and 达到调度间隔阈值:
        取出 waiting 中最早到达的 seq_group
        检查 prompt 长度 → 超限则标记 FINISHED_IGNORED
        can_allocate() → 判断 GPU 能否分配物理块做 prefill
            NEVER → prompt 太长，跳过
            LATER → GPU 空间不足，跳出循环
            OK   → 分配物理块，移入 running
        检查 max_num_batched_tokens / max_num_seqs 是否超限
```

#### 分支 2：Swapped 非空 或 Waiting 无法调度 → 调度 Running + Swapped

```
对 running 队列按到达时间排序（FCFS）:
    while running 非空:
        取出最早到达的 seq_group
        can_append_slot() → 判断能否为每个 seq 分配 1 个物理块做 decode
        if 不能:
            从 running 尾部抢占最晚到达的 seq_group（_preempt）
            重复直到有足够空间
        else:
            分配物理块（_append_slot，可能触发 copy-on-write）
            加入本轮 running

    if 本次没有新的抢占:
        while swapped 非空:
            can_swap_in() → 判断能否将 CPU 上的 KV Block 换回 GPU
            通过则 swap in + append_slot + 加入 running
```

### 调度间隔阈值：`_passed_delay`

问题：waiting 队列中源源不断有新请求，如果每次都优先处理 waiting（做 prefill），正在 decode 的请求就会一直得不到推进。

**解决方案**：设置调度间隔阈值，控制 waiting 队列的调度频率。

```
passed_delay = (当前时间 - waiting 中最早请求的到达时间)
             > (delay_factor × 上次 waiting 调度距离现在的间隔)
```

- `delay_factor` 太小 → 频繁处理新请求，旧请求迟迟得不到结果
- `delay_factor` 太大 → waiting 中的请求持续积压
- 如果 running 队列为空，则无论阈值如何都允许调度 waiting

### Prefill 分配判断：`can_allocate`

![[raw/assets/vllm-sched-04-can-allocate.jpg]]
*为 waiting 中的 seq_group 分配物理块做 prefill 的判断逻辑*

| 返回值 | 条件 | 含义 |
|--------|------|------|
| `OK` | `可用 block - 所需 block ≥ 水位线` | 可以分配 |
| `LATER` | `可用 block 不够但总 block 够` | 当前有其他请求占着空间，延迟处理 |
| `NEVER` | `总 block - 所需 block < 水位线` | Prompt 太长，超过 GPU 总容量，直接跳过 |

**水位线（watermark_blocks）**：缓冲区，防止一次调度把 KV Cache 显存打得太满。

### Decode 分配判断：`can_append_slot`

![[raw/assets/vllm-sched-05-can-append.jpg]]
*为 running 中的 seq_group 分配物理块做 decode 的判断逻辑*

- 每个 seq 在 decode 时生成 1 个 token，最坏情况需要 1 个新物理块
- 保守判断：`可用物理块数 ≥ seq_group 中 running 状态的 seq 数量`

### 抢占策略：`_preempt`

![[raw/assets/vllm-sched-06-preempt.jpg]]
*抢占策略：Swap vs Recomputation 的选择*

**后来先抢占**：从 running 队列尾部（最晚到达的）开始抢占。

| 策略 | 条件 | 操作 |
|------|------|------|
| **Swap** | seq_group 剩余生命周期并行 seq 数 > 1 | 所有 seq 的 KV Block 从 GPU swap 到 CPU，seq 状态改为 SWAPPED |
| **Recomputation** | seq_group 剩余生命周期并行 seq 数 = 1 | 释放所有物理块，seq 状态改为 WAITING，放回 waiting 队列**最前面** |

选择逻辑：seq 数量多时重新计算成本高，所以 swap；seq 数量少时直接重算更划算。

**Swap out 的前提**：seq_group 占用的 GPU 物理块数 ≤ CPU 可用物理块数。

### Continuous Batching 的实现

以上调度机制共同实现了 **iteration-level continuous batching**：

1. 每次 `step()` 结束后，完成的 seq 立即从 running 移除，释放物理块
2. 调度器重新决定下一轮的 batch 组成：新的 prefill 请求可以立刻填入
3. 不需要等整个 batch 全部完成才能处理新请求
4. 依赖 [[wiki/ai/paged-attention.md|PagedAttention]] 的细粒度 block 管理：释放的物理块立即可被新请求复用

### 核心思想

> 通过 PagedAttention 技术和「先来先服务，后来先抢占，GPU 不够先 swap 到 CPU」的调度策略，在每个推理阶段处理尽可能多的请求，解决高并发场景下的推理吞吐问题。在 1 次 step 中，所有 seq_group 要么全部做 prefill，要么全部做 decode。

## BlockManager 块管理器

BlockManager 是 Scheduler 下维护的核心组件，负责管理逻辑块→物理块的映射和物理块的分配/释放。存在两个版本：`BlockSpaceManagerV1`（默认，本文基于此）和 `BlockSpaceManagerV2`（改进中）。

![[raw/assets/block-mgr-01-arch.jpg]]
*BlockManager 在 Scheduler 中的位置，维护 BlockAllocator 和 block_tables 两个核心属性*

### 核心属性

| 属性 | 作用 |
|------|------|
| `BlockAllocator` | 物理块分配者，分为 `gpu_allocator` 和 `cpu_allocator` |
| `block_tables` | 字典 `{seq_id: List[PhysicalTokenBlock]}`，维护所有 seq 的物理块列表 |

BlockAllocator 有两种实现：

| 类型 | 说明 |
|------|------|
| **UncachedBlockAllocator** | 朴素分配，不做 prefix caching |
| **CachedBlockAllocator** | 基于 prefix caching 思想分配和管理物理块 |

### 物理块与逻辑块结构

**物理块（PhysicalTokenBlock）**：

| 属性 | 说明 |
|------|------|
| `device` | GPU / CPU |
| `block_number` | 该设备上的全局 block index |
| `block_size` | 槽位数（默认 16） |
| `block_hash` | 物理块的 hash 值（prefix caching 使用，非此场景为 -1） |
| `num_hashed_tokens` | hash 值由多少个前置 token 计算而来 |
| `ref_count` | 被多少个逻辑块引用 |
| `last_accessed` | 最后使用时间（prefix caching 使用） |
| `computed` | 是否被计算过（prefix caching 使用） |

**逻辑块（LogicalTokenBlock）**：每个 seq 实例维护自己的逻辑块列表，记录 token_ids 和 num_tokens。逻辑块本身不存 KV Cache 数据，只是「槽位规划」。

**映射关系**：每个 seq 维护逻辑块列表，BlockManager 的 `block_tables` 维护物理块列表，通过 `seq_id` 建立「逻辑块→物理块」的映射。

### UncachedBlockAllocator：Prefill 分配

![[raw/assets/block-mgr-02-prefill-alloc.jpg]]
*为 waiting 中的 seq_group 分配 prefill 物理块的流程*

流程：
1. 取出 seq_group 中唯一的 prompt seq（waiting 中每个 group 只有 1 个 seq）
2. 遍历该 seq 的所有逻辑块，每块分配一个空闲物理块
3. 设置 `ref_count = num_seqs`（因为 seq_group 内所有 seq 共享 prompt 的物理块）
4. 为 seq_group 内所有 seq 复制相同的 block_table

**关键**：调度器只制定「物理块分配方案」，不实际写入 KV Cache 数据。CacheEngine 后续按此方案执行实际数据操作。

### UncachedBlockAllocator：Decode 分配（append_slot）

![[raw/assets/block-mgr-03-decode-alloc.jpg]]
*为 running 中的 seq 分配 decode 物理块的流程（含 Copy-on-Write）*

每个 seq 在 decode 时生成 1 个 token，最坏情况需要 1 个新物理块。`append_slot()` 的判断逻辑：

| 条件 | 操作 |
|------|------|
| 物理块数 < 逻辑块数 | 分配新物理块，返回 None |
| 物理块数 == 逻辑块数，且 `ref_count == 1` | 继续使用当前块的空槽位，返回 None |
| 物理块数 == 逻辑块数，且 `ref_count > 1` | **触发 Copy-on-Write**：分配新物理块替换旧的，释放旧块引用，返回 `(src_block, dst_block)` |

Copy-on-Write 触发时机：最后一个物理块被多个 seq 共享（如 Parallel Sampling 分叉后），某个 seq 写入新 token 时不能覆盖共享数据，必须拷贝一份。

## Prefix Caching（CachedBlockAllocator）

Prefix Caching 的核心思想：如果多个请求的 prompt 共享相同前缀（如 system message），它们可以复用存储和计算。

![[raw/assets/prefix-cache-01-flow.jpg]]
*使用 CachedBlockAllocator 时 prefill 阶段的物理块分配流程*

### Hash 值计算

hash 值是 prefix caching 的核心——相同 hash 值的物理块可以复用。

```
hash(逻辑块 i) = hash(tuple(截止到逻辑块 i 的所有 token_ids, lora_int_id))
num_tokens(逻辑块 i) = (i + 1) × block_size
```

![[raw/assets/prefix-cache-02-hash.jpg]]
*Prefill 阶段每个物理块的 hash 值和对应的 num_tokens*

**关键特性**：
- hash 是 **block-level 维度**的，每次计算包含当前块及之前所有块的 token
- 这样做是为了找到**最长可复用的 prefix**
- 即使两个 prompt 大部分相同但开头不同，也无法复用（因为位置编码参与 KV Cache 计算）

![[raw/assets/prefix-cache-03-example1.jpg]]
*例1：seq1 的 block0-2 可复用 seq0 的（相同 prefix），block3 不同需新分配*

![[raw/assets/prefix-cache-04-example2.jpg]]
*例2：仅中间部分相同不够，prefix 必须从头开始匹配*

### Evictor 驱逐器

CachedBlockAllocator 内部维护一个 Evictor（默认 LRUEvictor），管理暂时不用的物理块：

| 组件 | 作用 |
|------|------|
| `cached_blocks` | 正在被使用的物理块 `{block_hash: PhysicalTokenBlock}` |
| `evictor.free_table` | 暂时不用的物理块（ref_count=0 但未释放） |

**设计理由**：prefix caching 下，一个物理块暂时没用了不立即释放——可能不久后有相同 prefix 的新请求可以复用。

**可用物理块 = cached_blocks + evictor.free_table**

**驱逐策略**（空间不够新建物理块时）：
1. LRU（Least Recently Used）：优先驱逐最久未使用的
2. 同 LRU 时间下：优先驱逐 `num_hashed_tokens` 最大的（最占存储）
3. 仍相同则随机驱逐一个

### Prefill 阶段的 Prefix Caching 分配

为 waiting 中 seq_group 的每个逻辑块分配物理块时：

1. 计算该逻辑块的 hash 值
2. 检查 `evictor.free_table` 中是否有同 hash 的物理块 → 有则直接复用
3. 检查 `cached_blocks` 中是否有同 hash 的物理块 → 有则 ref_count +1
4. 都没有 → 检查空间够不够新建：
   - 空间够 → 新建物理块
   - 空间不够 → 从 evictor 中驱逐一块腾出空间，设置新 hash

### Decode 阶段的 Prefix Caching 分配

![[raw/assets/prefix-cache-05-decode-flow.jpg]]
*Decode 阶段使用 Prefix Caching 的完整流程（以 Parallel Sampling n=2 为例）*

Decode 阶段与 Prefill 阶段的关键区别：

| 维度 | Prefill 阶段 | Decode 阶段 |
|------|-------------|------------|
| hash 计算 | 每个逻辑块都有真实 hash | 物理块**未满时**使用默认伪 hash（`count()` 自增） |
| 复用时机 | 立即检查是否有可复用块 | 物理块**满了以后**才计算真实 hash 并检查复用 |
| 目的 | 跨请求共享 prompt 前缀 | 发现可复用的已完成物理块 |

**物理块满时的 `_maybe_promote_last_block` 逻辑**：
1. 检查最后一个物理块是否满了
2. 满了 → 计算新 hash（包含所有 prefix token）
3. 在 `cached_blocks` 和 `evictor` 中搜索同 hash 的物理块
4. 找到 → 释放当前块，复用旧块
5. 没找到 → 用新 hash 替换旧的默认 hash

**设计直觉**：decode 阶段的 prefix caching 不是频繁复用，而是**累积到物理块满时做一次长段复用**，便于管理且减少开销。

## CUDA Graphs（V1）

CUDA Graphs 是一种 GPU 优化技术：将一系列 GPU 操作（kernel launch、memcpy 等）录制为一张「图」，后续直接重放整张图，跳过每次调用的 CPU 端开销（kernel launch latency）。在 LLM decode 阶段，每个 token 生成的计算图结构相同，非常适合 CUDA Graphs 加速。

### 核心问题

vLLM V1 中，batch 在运行时可能是 prefill/mixed（非均匀）或 pure decode（均匀），不同类型需要不同的 CUDA Graphs 策略。之前的实现将 CUDA Graphs 和编译逻辑紧耦合，导致全有或全无的体验。

### 五种 CUDAGraphMode

| 模式 | 策略 | 适用场景 |
|------|------|----------|
| `NONE` | 关闭 CUDA Graphs | 调试 |
| `PIECEWISE` | Attention 等 CG 不兼容操作保持 eager，其余录制 | 最灵活，需 piecewise 编译 |
| `FULL` | 对非均匀 batch 录制完整 CG，均匀 decode 复用同 size 的 CG | 小模型/短 prompt |
| `FULL_DECODE_ONLY` | 仅对均匀 decode 录制完整 CG，prefill/mixed 不用 | PD 分离中的 decode 实例，省内存 |
| `FULL_AND_PIECEWISE` | **默认**。均匀 decode 用 FULL，其他用 PIECEWISE | 最通用性能最佳，但内存占用最大 |

**术语**：pure decode（`max_query_len=1`）和 speculative decode（`max_query_len=1+num_spec_tokens`）统称**均匀 decode**；其余为**非均匀 batch**（prefill 或 mixed）。

### CudagraphDispatcher

中心控制器，维护两套有效的 dispatch key（FULL 集和 PIECEWISE 集），运行时根据 batch 组成分派：

```
BatchDescriptor(num_tokens, num_reqs, uniform, has_lora)
    ↓
CudagraphDispatcher.dispatch()
    ↓ 搜索优先级：FULL > PIECEWISE > None
返回 (runtime_mode, final_batch_descriptor)
```

**BatchDescriptor** 是 dispatch key，用最少字段唯一标识一个 batch。

### 嵌套 Wrapper 设计

使 FULL 和 PIECEWISE 模式共存的核心机制：

```
FULL mode wrapper（包裹整个模型）
├── Model
│   ├── PIECEWISE mode wrapper（包裹每个 piecewise backend）
│   │   ├── Linear 层...
│   │   └── Linear 层...
│   └── PIECEWISE mode wrapper...
└── ...
```

- FULL 模式激活时，PIECEWISE wrapper 不激活 → 安全录制完整 CG
- PIECEWISE 模式激活时，FULL wrapper 不激活 → 安全录制分段 CG
- NONE 模式时两者都不激活 → eager 执行

### Attention 后端兼容性

不同 attention 后端对 CUDA Graphs 的支持程度不同：

| 级别 | 含义 | 代表后端 |
|:----:|------|----------|
| `ALWAYS` | 支持 mixed-prefill-decode | FlashAttention v3, Triton Attention |
| `UNIFORM_BATCH` | 支持相同 query length 的 batch | FlashAttention v2, FlashMLA, FlashInferMLA |
| `UNIFORM_SINGLE_TOKEN_DECODE` | 仅支持 query_len==1 | FlashInfer, Mamba |
| `NEVER` | 不支持 | 未列出的后端 |

系统自动**降级**到最近的支持模式（如 `FULL` → `FULL_AND_PIECEWISE`）。

### 使用方式

```bash
vllm serve --model meta-llama/Llama-3.1-8B-Instruct \
  --compilation-config '{"cudagraph_mode": "FULL_AND_PIECEWISE"}'
```

## 相关概念

- [[wiki/ai/paged-attention.md|PagedAttention]] — vLLM 的核心技术，KV Cache 分块管理
- [[wiki/ai/kv-cache.md|KV Cache]] — 大模型推理中的键值缓存机制
- [[wiki/ai/disaggregated-inference.md|分离式推理架构]] — Prefill/Decode 分离与混合调度

## 来源

- [[raw/articles/图解大模型计算加速系列：vLLM源码解析1，整体架构.md]] — 整体架构
- [[raw/articles/图解大模型计算加速系列：vLLM源码解析2，调度器策略(Scheduler).md]] — Scheduler 完整调度策略
- [[raw/articles/图解大模型计算加速系列：vLLM源码解析3，块管理器BlockManager（上篇）.md]] — BlockManager + UncachedBlockAllocator
- [[raw/articles/图解大模型计算加速系列：vLLM源码解析3，Prefix Caching.md]] — CachedBlockAllocator + Prefix Caching
- [[raw/articles/CUDA Graphs.md]] — V1 CUDA Graphs 模式、CudagraphDispatcher 设计
- [[raw/articles/Paged Attention.md]] — PagedAttention CUDA kernel 实现细节
- vLLM 论文：Efficient Memory Management for Large Language Model Serving (arxiv 2309.06180)
- vLLM GitHub：github.com/vllm-project/vllm
- vLLM 2023 First Meetup PPT

## 待补充

- ~~[uncertain] Scheduler 的完整调度策略细节（需阅读源码解析系列第 2 篇）~~ ✅ 已补充
- ~~[uncertain] BlockManager 的具体实现（需阅读源码解析系列第 3 篇）~~ ✅ 已补充
- ~~[uncertain] Prefix Caching 机制~~ ✅ 已补充
- ~~[uncertain] CUDA Graphs 模式和调度~~ ✅ 已补充
- [uncertain] 多卡分布式（tp/pp）的细节
- [uncertain] Chunked Prefill（Prefill 和 Decode 混合调度）— 相关知识见 [[wiki/ai/disaggregated-inference.md|分离式推理架构]]
- [uncertain] step() 中模型推理完成后如何更新 seq_group 状态
