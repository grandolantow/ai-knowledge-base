# My AI Knowledge Base

本地优先的个人 AI 知识库，基于 Obsidian + Claudian + Claude Code/GLM 构建。

## 项目路径

```
/Users/xingchenpeng/projects/dev/my-ai-knowledge-base
```

## 目录结构

| 目录 | 用途 |
|------|------|
| `raw/` | 原始资料层：文章、论文、书籍、视频、转录等未加工素材 |
| `wiki/` | 长期知识层：经过整理和消化的结构化知识页面 |
| `notes/` | 临时笔记： fleeting notes 和 daily notes |
| `prompts/` | 可复用的提示词模板（ingest、query、lint 等） |
| `scripts/` | 辅助脚本 |

### raw/ 子目录

| 子目录 | 用途 |
|--------|------|
| `raw/inbox/` | 新资料的临时存放处 |
| `raw/articles/` | 文章 |
| `raw/papers/` | 论文 |
| `raw/books/` | 书籍笔记/摘录 |
| `raw/videos/` | 视频相关资料 |
| `raw/transcripts/` | 转录文本 |
| `raw/assets/` | 附件（图片、PDF 等） |

### wiki/ 子目录

| 子目录 | 用途 |
|--------|------|
| `wiki/ai/` | 人工智能相关 |
| `wiki/coding/` | 编程相关 |
| `wiki/productivity/` | 效率相关 |
| `wiki/business/` | 商业相关 |
| `wiki/people/` | 人物相关 |
| `wiki/tools/` | 工具相关 |
| `wiki/questions/` | 待研究的问题 |

## 工作流

```
collect → ingest → query → archive → lint → git commit
```

1. **Collect** — 将新资料放入 `raw/inbox/` 或对应的 `raw/` 子目录
2. **Ingest** — 使用 `prompts/ingest.md` 模板，将 raw 资料整理进 `wiki/`
3. **Query** — 使用 `prompts/query.md` 模板，基于 `wiki/` 回答问题
4. **Archive** — 将 notes/ 中值得保留的 fleeting notes 收录进 wiki
5. **Lint** — 使用 `prompts/lint.md` 模板，检查知识库健康状态
6. **Git commit** — 提交变更，保持版本记录

## Obsidian 使用说明

用 Obsidian 打开的是**整个项目根目录**（`/Users/xingchenpeng/projects/dev/my-ai-knowledge-base`），而不是 `wiki/` 子目录。这样可以同时访问 `raw/`、`wiki/`、`notes/` 等所有内容。

## 使用说明

详见 → [[wiki/guide.md]]

包含：项目概览、两层架构详解、目录说明、工作流详解（collect → ingest → query → archive → lint → commit）、与 Claudian / Claude Code / GLM CLI 的配合方式、最佳实践、常见问题。

---

## Quick Start（别人如何使用这个仓库）

这个仓库是一个**知识库模板 + 已安装 skill + 项目规则**的打包。clone 之后不需要重新安装 skill，但需要自行配置运行环境。

### 你需要准备什么

| 依赖 | 说明 | 是否随仓库附带 |
|------|------|:---:|
| 本仓库 | 知识库结构 + skill + 规则 | — |
| Obsidian | 知识库的可视化层 | ❌ 自行安装 |
| Claudian 插件 | Obsidian 内的 AI 交互层 | ❌ 自行安装 |
| Claude Code CLI | 命令行 AI 层（可选） | ❌ 自行安装 |
| API Key | AI 模型的调用凭证 | ❌ 自行配置 |
| karpathy-llm-wiki skill | 知识库工作流规则 | ✅ 已内置 |

### Step 1: Clone 仓库

```bash
git clone <repo-url>
cd my-ai-knowledge-base
```

确认 skill 文件随仓库一起带过来了：

```bash
ls .agents/skills/karpathy-llm-wiki/SKILL.md
ls CLAUDE.md
ls wiki/index.md
```

如果能看到以上文件，说明 skill 和项目规则已经就位，**不需要再运行 `npx add-skill`**。

### Step 2: 安装 Obsidian

从 [obsidian.md](https://obsidian.md) 下载安装。

打开时选择 **「打开文件夹作为仓库」**，指向本仓库的**根目录**：

```
/path/to/my-ai-knowledge-base
```

⚠️ **不要**打开 `wiki/` 子目录。必须打开根目录，这样才能同时访问 `raw/`、`wiki/`、`notes/`、`prompts/` 等所有内容。

### Step 3: 安装 Claudian 插件

Obsidian 插件是**每个 Vault 单独配置**的，即使别人装过，你也需要在自己的 Vault 里重新安装：

```
Settings → Community plugins → Browse → 搜索 Claudian → Install → Enable
```

> 不建议把 `.obsidian/plugins/` 提交到 Git——容易带入本地配置和版本冲突。

### Step 4: 配置 API Key

API Key **绝对不会随仓库提交**。你需要在 Claudian 中配置自己的凭证。

示例（Z.AI / GLM）：

```bash
ANTHROPIC_AUTH_TOKEN=你的_API_KEY
ANTHROPIC_BASE_URL=https://api.z.ai/api/anthropic
API_TIMEOUT_MS=3000000
ANTHROPIC_DEFAULT_OPUS_MODEL=GLM-5.1
ANTHROPIC_DEFAULT_SONNET_MODEL=GLM-5.1
ANTHROPIC_DEFAULT_HAIKU_MODEL=GLM-5.1
```

或者换成你自己的 Claude / OpenRouter / 任何 Anthropic-compatible API。

### Step 5: 安装 Claude Code CLI（可选）

如果你需要通过终端执行批量操作，安装 Claude Code：

```bash
# 确认是否已安装
which claude
claude --version

# 未安装的话
npm install -g @anthropic-ai/claude-code
```

### Step 6: 验证

在 Claudian 中开启对话，测试一下：

```
请执行 pwd，并确认当前目录是仓库根目录。不要修改文件。
```

如果能正常回复，说明环境配置完成。

### Step 7: 开始使用

```
# 收集新资料
帮我把这篇文章保存到 raw/articles/

# 整理进知识库
ingest raw/inbox/example.md

# 提问
总结一下我知道的关于 Transformer 的内容

# 健康检查
lint 一下知识库
```

详见 → [[wiki/guide.md]]

---

## Skill 安装说明

本仓库已内置 karpathy-llm-wiki skill（位于 `.agents/skills/karpathy-llm-wiki/`），clone 后可直接使用，不需要重新安装。

### 什么时候需要重新安装 skill？

| 场景 | 是否需要重新安装 |
|------|:---:|
| 正常 clone 本仓库 | ❌ 不需要，已内置 |
| 你不小心删除了 `.agents/skills/` 目录 | ✅ 需要 |
| `.agents/skills/` 没有 commit 进仓库 | ✅ 需要 |
| 你想用其他 Agent（Codex、OpenCode、Cursor、Gemini CLI 等） | ✅ 可能需要给对应 Agent 安装 |
| 你想更新到 skill 的最新版本 | ✅ 需要 |

### 如何安装 / 更新 skill

```bash
# 安装到 .agents/skills/（通用 Agent 格式）
npx add-skill Astro-Han/karpathy-llm-wiki

# 如果你还用 Claude Code，也可以安装到 .claude/skills/
# （具体取决于你的 Agent 工具链）
```

安装后确认：

```bash
ls .agents/skills/karpathy-llm-wiki/SKILL.md
```

### 关于 .claude/skills/ 和 .agents/skills/

```
.agents/skills/karpathy-llm-wiki/   ← 通用 Agent skill 目录（本仓库已包含）
.claude/skills/                     ← Claude Code 专用 skill 目录
skills-lock.json                    ← skill 版本锁定文件
```

- `.agents/skills/` 是通用格式，大多数 Agent 工具都能识别
- `.claude/skills/` 是 Claude Code 专用格式，如果只用 Claudian 可以不装
- 两者可以并存，内容相同

---

## 规则

- `raw/` 中的资料可以清理格式噪音，但不要改写观点
- `wiki/` 中的页面要写成长期知识页，而不是单篇文章摘要
- 新资料进入时，优先更新已有页面；只有出现新概念时才创建新页面
- 详细规则见 [[CLAUDE.md]]
