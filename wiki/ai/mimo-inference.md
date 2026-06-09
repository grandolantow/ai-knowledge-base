# MiMo 推理系统（Xiaomi）

小米 MiMo-V2.5 系列推理系统的端到端工程实践，核心架构特征是 **Hybrid SWA + MoE + 多模态**。Hybrid SWA 通过交错 Full Attention 与 Sliding Window Attention 层，将 KVCache 存储和注意力计算压缩到全注意力架构的约 1/7，但这一理论优势需要大量系统工程才能在生产中兑现。

- 博文：[Xiaomi MiMo, Explore and Love](https://mimo.xiaomi.com/blog/mimo-v2-5-inference)
- 基座框架：SGLang v0.5.5（后升级至 v0.5.7）

---

## Hybrid SWA：架构动机

MiMo-V2.5-Pro 共 70 层：10 层 Full Attention + 60 层 SWA（窗口大小 128）。

| 维度 | Full Attention | Hybrid SWA | 降幅 |
|------|:---:|:---:|:---:|
| 注意力计算量 | O(N²) | ~O(N²/7) | ~7× |
| KVCache 存储 | O(N) | ~O(N/7) | ~7× |

![[raw/assets/mimo-01-swa-compute.png]]
*Full Attention vs Hybrid SWA 的计算量对比*

![[raw/assets/mimo-02-swa-storage.png]]
*Full Attention vs Hybrid SWA 的 KVCache 存储量对比*

**关键洞察**：短序列收益有限，序列越长推理成本优势越大。

**工程挑战**：Hybrid SWA 引入了新的复杂性——KVCache 命中率管理、prefix 匹配、Full/SWA 双语义一致性、多级存储间的数据移动、分布式缓存状态同步等，使理论优势无法自动转化为生产效率。

---

## SWA-aware KVCache 管理

### 双池设计（Dual-Pool）

传统单 KV 池设计下，系统必须为所有层按 O(N) 分配显存，SWA 的窗口稀疏性无法被利用。

**解决方案**：拆分为两个独立池：

| 池 | 存储复杂度 | 说明 |
|---|:---:|------|
| **Full KV Pool** | O(N) | Full Attention 层使用，存储完整序列 KV |
| **SWA KV Pool** | O(W) | SWA 层使用，仅存储窗口内 KV |

系统层面的统一设计：
- **物理层**：两池独立管理，SWA 池按窗口驱逐，严格约束 O(W) 存储
- **逻辑层**：暴露单一序列视图，以 Full Attention index 为权威参考，维护 Full→SWA 映射
- **调度约束**：准入请求时同时验证 Full KV 和 SWA KV 容量
- **数据移动**：仅按 SWA mask 传输有效窗口数据

**效果**：KVCache 容量效率提升约 **7×**。

### Layerwise KVCache Prefetch

![[raw/assets/mimo-03-layerwise-prefetch.png]]
*Layerwise Prefetch 时序：(a) 串行等待 KVCache 加载；(b) 层级调度重叠 loadback 和计算，GPU 无需等待*

SWA 层只需 prefetch 少量 KV，使 Host-to-Device 的 KVCache 预取与计算近乎完美重叠，将推理中的缓存读取成本降至接近零。

### SWA-aware Prefix Cache Tree

传统 RadixAttention 的命中规则是「相同 token 序列 → 相同 KV」，这在 Full Attention 下成立，但在 SWA 下会**失效**。

#### 问题：为什么 RadixAttention 在 SWA 下会出错

用一个具体例子说明。假设 SWA 窗口 W=4，prefix tree 中有一个节点代表 token 序列 `[A, B, C, D, E, F, G, H]`：

```
Full Attention 层：该节点对应的 KV 完整存储 [A, B, C, D, E, F, G, H]（8 个 token 的 KV）
                   → prefix tree 命中时，8 个 token 全部可复用 ✅

SWA 层：          滑动窗口只保留最后 W=4 个 token 的 KV
                   → 实际只存了 [E, F, G, H] 的 KV
                   → [A, B, C, D] 的 KV 已被窗口淘汰，物理上不存在 ❌
```

此时如果 prefix tree 仍按「token 相等 → 命中」的规则报告「8 个 token 全部命中」，调度器会认为 SWA 层的 KV 也能复用，但实际上 **SWA 层只有尾部 4 个 token 的 KV 是有效的**。后续 attention 计算会读到无效或被覆盖的 slot，**直接破坏模型正确性**。

> 核心矛盾：prefix tree 节点的**逻辑生命周期**（token 序列完整存在）和 SWA KV 的**物理生命周期**（只保留窗口内 KV）不对齐。节点的序列长度不受窗口约束，可能远超窗口，也可能短于窗口。

#### 解决方案：prefix tree 语义三项修订

为修正此问题，prefix tree 语义需要三项修订：

1. **匹配规则升级为「window-safe length」**：除 token 相等外，**尾部 W 个 token 必须在 SWA 池中仍有有效 slot**。匹配长度裁剪到这个边界，超出部分视为未命中。
   - 上例中：Full Attention 层命中 8 个 token，但 SWA 层只有尾部 4 个 token 有效 → 报告 window-safe length = 4
   - 这确保从命中段取回的 KV 始终有效

2. **驱逐与请求生命周期绑定**：长 prefill 的每个 chunk 完成时、请求终止时、decode 每 N 个 token 时触发**窗口外 SWA 释放**，保持 SWA 池使用量恒定在 W 或 chunk 级别，不随序列长度增长。

3. **节点携带双索引**：每个节点记录**两套信息**：
   - **Full Attention 段索引**：决定逻辑顺序，参与 Full Attention 层计算
   - **SWA 段映射**：决定窗口安全性，记录哪些尾部 token 仍有有效 SWA KV
   - 驱逐独立管理：窗口外的 SWA 段可以独立驱逐而不影响 Full Attention 段（保持 prefix 对 Full Attention 层仍可复用），或者整段一起驱逐

![[raw/assets/mimo-04-prefix-tree.png]]
*SWA-aware prefix cache tree：每个节点记录 Full Attention 状态和 SWA 状态，追踪哪些尾部 token 仍有有效 SWA slot*

**净效果**：SWA 的容量压缩是**容量级**收益，命中率是**复用级**收益。引入 window-safe 规则后，原始命中率略有下降，但同样存储预算下可容纳的 token 数增长数倍，**有效命中率大幅提升**。

### 分布式缓存一致性优化

三层 HiCache 均重构为 SWA-aware 后，设备、主机、存储后端各自维护 SWA 有效状态，但异步数据管线、跨部署差异、共享 prefix 长度差异会导致不同步：

| 场景 | 问题 | 修复策略 |
|------|------|----------|
| 设备完整、主机缺失 | L3→L2 仅拉取尾部、prefix tree 重组未同步 | 主动检查 delta，补充主机 SWA 池，异步 D2H 写回 |
| 主机完整、设备缺失 | — | 自然在下一次 H2D 传输时对齐 |
| 高频序列 L3 prefix 被驱逐 | 长期未被直接访问导致存储策略驱逐 | 定期查询 L3 防止过早驱逐 |
| 中短序列 SWA 保留 | 多用户共享 system prompt 场景 | 在固定长度位置保留密集 SWA KV |

---

## GCache：分布式缓存基础设施

GCache 是小米存储团队开发的高性能通用缓存系统，在推理场景中作为 **L3 KVCache 存储**。

![[raw/assets/mimo-05-gcache-arch.png]]
*GCache 架构：多语言 SDK → gcache Server 集群（一致性哈希）→ 对象存储后端*

### 核心特性

| 特性 | 说明 |
|------|------|
| 去中心化元数据 | 一致性哈希定位存储，Master 仅管心跳和服务发现，IO 不经过 Master |
| 内存+磁盘两级缓存 | 冷数据从内存淘汰到磁盘，热数据从磁盘提升到内存；共享内存持久化，重启不丢缓存 |
| 多语言 SDK | 专用线程做请求切片和分发，不占用用户线程；异步回调支持 KV/batch/CUDA stream 级别 |
| RDMA 通信 | 优先使用 GPU NIC，NUMA 绑定 + 同轨亲和；1MB IO 下单进程 RDMA 读吞吐 170 GB/s（280μs 延迟），GDR 场景 350 GB/s |

### 成本优化

- **GPU 机器共部署**：不使用专用存储机器，占用 Prefill/Decode 节点部分内存 + 内置 NVMe SSD，实现**零额外存储成本**
- **单副本存储**：通过一致性哈希分组、硬件故障检测 + 自动数据迁移、SDK 超时回退重计算，维持单副本即可保证可用性

### 缓存命中率

SWA 的低存储开销 + GCache 大容量 L3 → Cache TTL 显著延长 → 命中率提升：

| 场景 | 服务端 KV Cache 命中率 |
|------|:---:|
| 主流高质量 harness 框架 | **93%** |
| 重度用户（持续高强度使用） | **≥95%** |

---

## 调度优化

### KVCache 亲和性调度

LLM-Router（自研）通过 Redis 维护中心化状态，在多个 Prefill 实例中优先路由到**已缓存当前请求 prefix** 的节点，同时**平衡负载**：

```
score(worker) = matchWeight × prefix_match_percentage − normalized_load
```

**效果**：L2 缓存命中率提升 ~**25%**，单节点输入吞吐提升 ~**30%**。

### TTFT 优化：缓存感知优先级

传统 FCFS 不区分缓存命中率高低，导致高命中率请求等待低命中率请求完成，TTFT P99 异常。

**策略**：优先调度未缓存 token 更少的请求 + 等待时间惩罚机制防饥饿。

![[raw/assets/mimo-06-ttft.png]]
*FCFS vs 缓存感知调度的 TTFT 对比：长请求 P90 降低 30.5%，短请求 TTFT 基本不变*

**效果**：长请求 TTFT P90 降低 ~**30%**，短请求服务质量不受影响。

---

## Prefill 优化

### EP 并行度配置

更小的 EP（Expert Parallelism）→ 更少跨机通信、更少 DP 间的 attention 负载不均衡、每机更多 expert 改善 MoE 均衡。

SWA 优化前：KVCache 需存储所有 token → EP 必须更大；优化后：仅存储窗口内 KV → EP 缩减至原来一半，端到端性能提升 ~**40%**。

### Length Bucketing 策略

![[raw/assets/mimo-07-length-bucketing.png]]
*固定 16K 计算 chunk 下，prefill 吞吐随 prefix 缓存长度增加急剧下降（1M prefix 时仅剩 ~12%）*

长请求和短请求混合时产生两类负载不均：
1. **DP-Attention 同步**：短请求被长请求拖慢
2. **Chunked Prefill 干扰**：短 prefix 请求被长 prefix 请求拖慢

**策略**：三级长度分桶（0-64K / 64K-256K / 256K-1M），相似负载特征的请求聚合到同一桶。

### MoE 负载均衡

![[raw/assets/mimo-08-moe-balance.png]]
*各层 expert 均衡度（mean/max token count 比值），平均 0.8495，接近理想值 1.0*

预训练阶段已引入负载均衡目标，推理时无需额外策略即可达到 ~0.85 的负载因子。

### NUMA 冲突修复

Ubuntu 系统的 `numa_balancing` 内核参数与 SGLang 的 numa-node 配置冲突 → 计算核之间出现偶发大间隔 → 跨 rank 同步被最慢 rank 瓶颈。

禁用 `numa_balancing` → 端到端性能提升 ~**10%**。

---

## Decode 优化

### GPU 显存优化

| 优化项 | 效果 |
|--------|------|
| Decode KVCache SWA 支持 | 有效容量 **~5×** |
| PD 分离 KVCache 预分配优化 | 预分配从 GPU 移至 CPU，decode 实际开始时才传输到 GPU |
| CUDA Graph 内存调优 | 减少浪费内存，增加 KVCache 容量 |

### MTP（Multi-Token Prediction）

MiMo-V2.5 原生支持 3 层 MTP 加速 decode。之前 prefill 未启用 MTP，导致前 128 个 decode token 的 MTP 层 KVCache 无效、预测接受率极低。

**修复**：在 prefill 阶段引入 MTP 支持 + HiCache L2/L3 适配。

| Token 范围 | 加速比 |
|:---:|:---:|
| 0–128 | **2.3×** |
| 128–256 | **1.5×** |

---

## 多模态推理优化

基于 SGLang v0.5.7 EPD（Encoder-Prefill-Decode 分离）设计进行工程优化，**Encoder 吞吐翻倍**（QPS 15→30）且无延迟回退。

### 架构优化

| 优化 | 说明 |
|------|------|
| 多模态 embedding 异步传输 | 在 prefill 调度主循环中支持跨 TP rank 的异步复制，与 prefill 推理重叠 |
| Encoder 数据并行 | Encoder 模型小，TP>1 反而退化；改用 TP=1 + 数据并行 |
| Encoder 跨请求 batch | 聚合同模态请求，合并为单次 forward 后按请求拆分 |

### 预处理优化

| 优化 | 效果 |
|------|------|
| GPU 图像预处理 | resize/normalize/patchify 移至 GPU，消除 CPU 瓶颈 |
| 并行图片下载解码 | 多进程下载 + PIL 解码，避免串行延迟和 GIL 争用 |
| 下载与推理流水线化 | 消息队列解耦下载和推理，batch 内重叠 |
| 并行视频解码 | 帧提取索引均分 N 块，独立 VideoDecoder 并行解码；1 小时视频从 **156s→23s** |

### 缓存优化

| 优化 | 效果 |
|------|------|
| Encoder 一致性哈希 | 相同 key 路由到同一 Encoder，命中率 **+30%** |
| 节点内 embedding 缓存共享 | 共享内存实现多 Encoder GPU 间缓存共享 |

---

## 相关概念

- [[wiki/ai/kv-cache.md|KV Cache]] — Hybrid SWA 优化 KVCache 存储的核心对象
- [[wiki/ai/paged-attention.md|PagedAttention]] — Prefix Cache Tree 基于 RadixAttention 扩展
- [[wiki/ai/disaggregated-inference.md|分离式推理架构]] — MiMo 采用 PD 分离 + EPD 分离部署
- [[wiki/ai/vllm.md|vLLM]] — 另一种推理引擎的 KVCache 管理和调度策略

## 来源

- [[raw/articles/Xiaomi MiMo, Explore and Love.md]] — 本文主要来源（小米官方博文）
- [MiMo 官方博客](https://mimo.xiaomi.com/blog/mimo-v2-5-inference)

## 待补充

- [uncertain] Hybrid SWA 的 Full/SWA 层分配策略（如何选择哪些层用 Full Attention）
- [uncertain] GCache 的具体一致性哈希实现和故障恢复细节
- [uncertain] EPD（Encoder-Prefill-Decode）三阶段分离的完整架构图
- [uncertain] MTP（Multi-Token Prediction）的原理和接受率计算方法
