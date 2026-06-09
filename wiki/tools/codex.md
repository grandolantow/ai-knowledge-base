# OpenAI Codex CLI

OpenAI Codex 是一个本地优先的 AI 编程助手（2025 年 4 月以 CLI 首发，后扩展到桌面应用、VS Code/Cursor 插件、云端版本）。核心理念：**一个文件夹 + 一个 markdown 配置文件 + 一个能读取所有文件的 AI Agent + Skills / MCP / Automations / 内置浏览器**。2026 年 4 月拥有约 400 万周活跃用户，是 Claude Code 最直接的竞争对手。

- 官方最佳实践：[OpenAI Developer Docs](https://openai.com/index/codex/)
- CLI / 桌面应用 / IDE 插件 / 云端版本

---

## 六个核心支柱

1. **从正确的任务上下文出发** — Prompt 包含四要素
2. **AGENTS.md 持久指引** — 一次写入，永久生效
3. **配置文件统一行为** — 跨会话、跨入口一致
4. **MCP 连接外部系统** — GitHub/Vercel/Notion 等
5. **Skills 封装可复用方法** — 重复 prompt → Skill
6. **Automations 自动化稳定流程** — Skill 稳定后 → Automation

---

## Prompt 四要素框架

| 要素 | 说明 | 示例 |
|------|------|------|
| **Goal** | 想改什么、想做什么 | "减少 `src/checkout/` 里重复的支付校验逻辑" |
| **Context** | 相关文件、目录、报错信息 | "相关文件在 `src/checkout/` 和 `src/orders/validation.ts`" |
| **Constraints** | 规范、架构约定、安全要求 | "不改变公开 API 响应格式，不引入新依赖" |
| **Done when** | 什么条件满足才算完成 | "`pnpm test --filter checkout` 全部通过，diff 只涉及 `src/checkout/`" |

**推理级别选择**：Low（快速明确任务）/ Medium（推荐，性价比最优）/ High（复杂改动）/ Extra High（长时间 agentic 任务）。不是所有任务都需要最高级别。

---

## AGENTS.md：持久指引

`AGENTS.md` 放在项目根目录，每次打开新对话时自动加载。它告诉 AI Agent：你是谁、项目是什么、约束是什么。

### 应覆盖的内容

- 仓库结构和重要目录
- 如何运行、构建、测试、lint
- 工程规范和 PR 要求
- 约束和「不能做」的边界
- 验收标准和验证方式

### 三级优先级

| 级别 | 位置 | 作用 |
|------|------|------|
| 全局 | `~/.codex/AGENTS.md` | 个人默认值 |
| 仓库 | 项目根目录 `AGENTS.md` | 团队共享标准 |
| 子目录 | 子目录 `AGENTS.md` | 局部规则，优先级最高 |

**快速起点**：CLI 中跑 `/init` 自动生成初始版本。**让 Codex 帮你写**：告诉它项目目标，让它起草 AGENTS.md，然后修改。

### 进化原则

- 短而准确 > 长而模糊。先写基础，发现重复错误后再增加规则
- Codex 犯了同一个错误两次 → 做复盘 → 更新 AGENTS.md
- 文件太长时，把具体指导抽成独立 markdown 文件，AGENTS.md 中引用

---

## 复杂任务：先规划再动手

### 三种规划方式

1. **Plan mode**：CLI 中 `/plan` 或 `Shift+Tab`，Codex 先收集上下文、提问、建计划，不立即写代码
2. **让 Codex 来问你**：直接说「我想做 X，先问我几个问题，挑战我的假设，帮我理清需求」
3. **PLANS.md 模板**：在仓库维护执行计划模板，配置 Codex 按模板处理长期任务

### 典型两步走模式

1. 第一条 prompt：「先读代码，不要改文件。解释当前流程，列出需要改动的文件，给最小化方案」
2. Review 方案后第二条 prompt：「按确认的方案实现。保持现有接口不变。改完跑测试，列出测试盲区」

---

## 配置文件

`config.toml` 定义持久偏好：模型选择、推理强度、沙箱模式、审批策略、MCP、profiles 等。

| 级别 | 位置 | 作用 |
|------|------|------|
| 全局 | `~/.codex/config.toml` | 个人默认值 |
| 仓库 | `.codex/config.toml` | 项目专属配置 |
| 临时 | 命令行参数 | 一次性调整 |

---

## MCP：连接外部系统

使用**模型上下文协议（MCP）**——与 Claude Code 共用的开放标准。回报最快的三种：

| MCP | 用途 |
|-----|------|
| **GitHub** | 读仓库、创建分支、发起 PR、评论 issue |
| **Vercel** | 部署、检查状态、回滚 → 完整「构建→提交→部署」循环 |
| **Notion / Drive** | 提取内部文档作为上下文，决策写回知识库 |

---

## Skills：封装可复用方法

Skill 是 Codex 按需加载的可重用配方，核心是一个 `SKILL.md` 文件。

### 存储位置

| 级别 | 路径 | 作用 |
|------|------|------|
| 全局 | `~/.agents/skills/` | 所有项目可用 |
| 项目级 | 项目内 `.agents/skills/` | 仅该项目，可提交 git |

### 设计原则

- 每个 Skill 聚焦一件事
- 从 2-3 个具体用例出发
- 定义清晰的输入输出
- Description 要包含触发词（Codex 根据描述匹配隐式调用）
- 两种调用方式：显式（`/skills` 或 `$skillname`）和隐式（描述匹配自动触发）

### 跨平台标准

Skills 已成为跨平台 Agent Skills 标准——相同格式可在 **Codex、Claude Code、Gemini CLI、Cursor** 中使用。写一次，到处运行。

### 创建方法

推荐用 `$skill-creator` Skill 生成第一版，`$skill-installer` Skill 安装到本地。

---

## Automations：自动化稳定流程

在 Codex App 的 Automations 标签配置：选择项目、prompt（可调用 Skills）、频率、运行环境（worktree 或本地）。

**适合自动化的任务**：
- 总结最近 commit
- 扫描可能 bug
- 起草发版说明
- 检查 CI 失败
- 生成每日站会摘要

**关键注意**：自动化面板的模型选择**不会继承活跃对话的设置**，要为每个自动化任务明确设置模型。

**Skills 和 Automations 的分工**：Skills 定义方法，Automations 定义节奏。工作流不稳定 → 先做 Skill → 稳定后再自动化。

---

## Session 管理

| 实践 | 说明 |
|------|------|
| **每个任务一个线程** | 不是每个项目一个线程。单线程积累所有工作会导致上下文膨胀 |
| **`/fork`** | 基于当前线程创建分支，保留原始记录。方向分叉时使用 |
| **`/compact`** | 线程过长时生成摘要版上下文（Codex 也会自动 compact） |
| **`/plan`** | 进入规划模式 |
| **`/review`** | PR 风格 review（对比 base branch / 未提交改动 / 特定 commit） |
| **`/resume`** | 恢复保存过的会话 |
| **`/agent`** | 多 agent 并行时切换活跃线程 |

### 线程模式

| 模式 | 适用场景 |
|------|----------|
| **Local** | 小修改，信任 AI Agent 时使用 |
| **Worktree** | 任何重要构建的默认选择——独立分支，出错直接删除 |
| **Cloud** | 长时间自动化任务，笔记本可关机 |

### 并行工作

好的并行：后端改动 + 文档更新 / 写测试 + 查根因 / 多方案对比 / 实现 + review
不好的并行：多 agent 改同一批文件 / 需求未确认就多实现 / schema 和调用方同时改

---

## 八个常见错误

| # | 错误 | 正确做法 |
|---|------|----------|
| 1 | 持久规则堆在 prompt 里 | 写进 AGENTS.md |
| 2 | 不告诉 Codex 怎么运行/测试代码 | AGENTS.md 写清楚验证命令 |
| 3 | 复杂任务跳过规划 | 先 Plan mode |
| 4 | 没弄清工作流就给完整权限 | 从收紧权限开始 |
| 5 | 不用 worktree 同时改同一批文件 | git worktree 隔离 |
| 6 | 不稳定就自动化 | 先稳定 Skill，再自动化 |
| 7 | 像盯初级员工一样盯着 | 启动后去做自己的事，回来 review |
| 8 | 每个项目一个线程 | 每个任务一个线程 |

---

## 完整工作流

### 初始化（一次性）

1. `/init` 生成 AGENTS.md
2. 修改 AGENTS.md：实际构建/测试/约束/pattern
3. `~/.codex/config.toml` 配置个人默认值
4. 接入高价值 MCP 服务器（一两个就够）

### 日常任务

1. 每个任务开独立线程
2. 按四要素写 prompt
3. 复杂任务先 Plan mode
4. 启动后去做其他工作
5. 回来 diff 面板 review
6. 稳定 pattern → 封装 Skill

### 持续改进

1. 同错两次 → 更新 AGENTS.md
2. Skill 稳定 → 设置 Automation
3. 定期回顾 session，更新配置

## 来源

- [[raw/articles/把 Codex 用到极致 ！OpenAI 官方最佳实践完整解读.md]] — OpenAI 官方最佳实践逐条拆解
- [[raw/articles/30分钟掌握Codex的97%功能(完整教程).md]] — 14 步完整教程
- [OpenAI Codex Best Practices](https://openai.com/index/codex/)
