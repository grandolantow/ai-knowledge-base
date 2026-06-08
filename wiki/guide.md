# 使用说明

本文档详细介绍如何使用这个本地优先 AI 知识库。

---

## 一、项目概览

这是一个**本地优先**的个人知识管理系统，由三个工具协作完成：

| 工具 | 角色 |
|------|------|
| **Obsidian** | 知识的可视化层：浏览、编辑、搜索、图谱 |
| **Claudian** | Obsidian 内的 AI 交互层：对话、指令、上下文感知 |
| **Claude Code / GLM** | 命令行 AI 层：批量处理、脚本执行、复杂任务 |

核心理念：**你拥有所有数据**。所有内容以 Markdown 文件存储在本地，git 追踪版本，不依赖任何云服务。

---

## 二、核心概念：两层架构

知识库采用「原料 → 成品」的两层架构，灵感来自 karpathy/llm.c wiki 风格：

```
raw/（原始资料层）     →    wiki/（长期知识层）
─────────────────────────────────────────────
未加工的素材               经过整理的结构化知识
保留原文、不改观点         长期维护、持续迭代
按来源分类存放             按主题分类存放
```

### 为什么分两层？

- **raw/** 是你的「证据库」——所有 wiki 里的结论都要能追溯到 raw 里的原始资料
- **wiki/** 是你的「知识库」——写成长期可用的知识页，而不是一次性的文章摘要
- 分层让「收集」和「消化」解耦：你可以快速囤积资料，然后选择时间慢慢整理

---

## 三、目录详解

### raw/ — 原始资料层

```
raw/
├── inbox/       # 新资料的临时入口，所有新东西先进这里
├── articles/    # 网页文章、博客帖子
├── papers/      # 学术论文
├── books/       # 书籍摘录、读书笔记
├── videos/      # 视频相关资料（URL、笔记）
├── transcripts/ # 音频/视频转录文本
└── assets/      # 附件（图片、PDF、截图等）
```

**使用方式：**

1. 把任何你感兴趣的资料丢进 `raw/inbox/`
2. 也可以直接放入对应子目录（如果你已经知道分类）
3. raw 里的文件**不会被删除**，它们是知识库的原始证据
4. AI 处理时会清理格式噪音（多余空行、HTML 标签等），但**不会改写观点**

**文件命名建议：**

```
raw/articles/2026-06-08-attention-is-all-you-need.md
raw/papers/2026-06-08-transformer-architecture.md
raw/inbox/2026-06-08-some-interesting-link.md
```

用日期前缀方便排序，名称尽量简短描述性。

### wiki/ — 长期知识层

```
wiki/
├── index.md        # 全局知识索引（核心文件）
├── log.md          # 操作日志
├── ai/             # 人工智能（ML、DL、LLM、Agent…）
├── coding/         # 编程（语言、框架、架构、范式…）
├── productivity/   # 效率（工作流、方法论、工具链…）
├── business/       # 商业（产品、市场、投资、管理…）
├── people/         # 人物（传记、观点、影响…）
├── tools/          # 工具（软件、硬件、服务…）
└── questions/      # 待研究的开放问题
```

**使用方式：**

- wiki 页面是**长期维护的**，不是一次写完就扔的
- 一个概念一个页面，例如 `wiki/ai/transformer.md` 涵盖你关于 Transformer 的所有认知
- 新资料进来时，**优先更新已有页面**而不是创建新页面
- 只有出现真正的新概念时才创建新页面

**wiki 页面的标准结构：**

```markdown
# 页面标题

一句话概括这个概念是什么。

---

## 核心要点

- 要点 1
- 要点 2

## 详细说明

正文内容...

## 关键人物 / 项目

- [[wiki/people/karpathy|Andrej Karpathy]]

## 相关概念

- [[wiki/ai/attention-mechanism|Attention Mechanism]]
- [[wiki/ai/rlhf|RLHF]]

## 来源

- [[raw/papers/2026-06-08-transformer-architecture.md]]
- [[raw/articles/2026-06-08-attention-explained.md]]

## 待澄清

- [uncertain] 具体的参数量级还需确认
```

### notes/ — 临时笔记

```
notes/
├── daily/    # 每日笔记，记录当天想法、待办、灵感
└── fleeting/ # Fleeting notes，一闪而过的想法，快速记录
```

**使用方式：**

- 随手记，不用纠结格式
- **不会自动进入 wiki/**，除非你明确说「收录」「ingest」「保存到 wiki」
- daily notes 可以用 Obsidian 的 Daily Notes 核心插件或 Templater 自动创建

### prompts/ — 提示词模板

```
prompts/
├── ingest.md  # 资料整理提示词
├── query.md   # 知识查询提示词
└── lint.md    # 健康检查提示词
```

这些是给 AI 助手用的「操作手册」。当你给 AI 下达指令时，可以引用这些模板，确保 AI 按照统一流程工作。

### scripts/ — 辅助脚本

存放自动化脚本，比如批量重命名、格式转换等。初始为空，按需添加。

---

## 四、工作流详解

完整循环：

```
collect → ingest → query → archive → lint → git commit
```

### 1. Collect（收集）

**你手动做的事：**

- 在浏览器看到好文章 → 复制全文到 `raw/inbox/` 或 `raw/articles/`
- 读了一篇论文 → 把笔记/摘录存到 `raw/papers/`
- 看了一个视频 → 把链接和笔记存到 `raw/videos/`
- 有一个灵感 → 快速写在 `notes/fleeting/` 里
- 也可以让 AI 帮你：把 URL 给 AI，让它抓取并保存到 raw

**示例对话：**

```
你：帮我保存这篇文章到 raw：https://example.com/article-about-ai

AI：已保存到 raw/articles/2026-06-08-article-about-ai.md
```

### 2. Ingest（消化整理）

**触发方式：** 你说「帮我整理这篇文章」「ingest 这个资料」「把这个加入知识库」

**AI 会做什么：**

1. 读取 `CLAUDE.md` 了解规则
2. 阅读 raw 文件，提取核心概念
3. 检查 `wiki/index.md` 看哪些概念已有页面
4. **优先更新已有页面**，将新知识融入
5. 只在新概念出现时创建新页面
6. 如有观点冲突，保留冲突并标注来源
7. 更新 `wiki/index.md` 和 `wiki/log.md`
8. 列出所有修改，让你确认

**示例对话：**

```
你：帮我 ingest raw/articles/2026-06-08-attention-explained.md

AI：
已处理 raw/articles/2026-06-08-attention-explained.md

更新了以下页面：
- wiki/ai/transformer.md — 补充了 Scaled Dot-Product Attention 的说明
- wiki/ai/attention-mechanism.md — 新增了 Multi-Head Attention 段落

新建了以下页面：
- wiki/ai/positional-encoding.md — 新概念

已更新 wiki/index.md 和 wiki/log.md。
请查看 git diff 确认变更。
```

### 3. Query（查询问答）

**触发方式：** 你问任何问题，比如「Transformer 和 RNN 有什么区别？」「我知道哪些关于 RLHF 的内容？」

**AI 会做什么：**

1. 先读 `wiki/index.md` 找到相关页面
2. 阅读相关 wiki 页面的完整内容
3. **只基于 wiki/ 回答**，不引入外部未验证信息
4. 引用具体页面作为来源
5. 信息不足时明确告诉你缺口在哪

**示例对话：**

```
你：总结一下我知道的关于 Transformer 的内容

AI：
根据 wiki/ai/transformer.md，你对 Transformer 的了解包括：

1. 核心架构：基于 Self-Attention 机制，替代了传统的 RNN 序列处理
2. 关键组件：Multi-Head Attention、Positional Encoding、Feed-Forward Network
3. 训练方法：[uncertain] 目前 wiki 中缺少训练细节

知识缺口：训练技巧、Scaling Law 相关内容尚未收录。

来源：wiki/ai/transformer.md, wiki/ai/attention-mechanism.md
```

### 4. Archive（归档收录）

**触发方式：** 你说「把这个笔记收录到 wiki」「保存到 wiki」

**AI 会做什么：**

- 把 `notes/` 中值得保留的临时笔记按 ingest 流程整理进 wiki
- 不是所有笔记都需要收录——只有你明确要求的才会处理

**示例对话：**

```
你：把 notes/fleeting/2026-06-08-idea-about-agent.md 收录到 wiki

AI：已整理到 wiki/ai/agent-architecture.md，这是一个新概念页面。
请查看 git diff 确认。
```

### 5. Lint（健康检查）

**触发方式：** 你说「检查知识库」「lint 一下」

**AI 会检查：**

| 类别 | 检查项 |
|------|--------|
| 链接 | 失效的 `[[wikilink]]`、raw 引用文件不存在 |
| 结构 | 孤儿页面（未在 index 中登记）、index 缺失条目、重复概念 |
| 内容 | 冲突观点未标记、高频概念无独立页面 |

**AI 会自动修复**确定性问题（失效链接修正、index 补充），涉及判断的问题只出报告。

**示例对话：**

```
你：lint 一下知识库

AI：
## 自动修复
- 修正了 wiki/ai/transformer.md 中指向不存在的 [[wiki/ai/rnn]] 的链接 → [[wiki/coding/rnn]]
- 补充了 wiki/index.md 中缺失的 wiki/ai/positional-encoding.md 条目

## 待处理报告
- ⚠️ 重复概念：wiki/ai/llm.md 和 wiki/ai/large-language-models.md 内容高度重叠，建议合并
- ⚠️ 高频概念：「RLHF」被引用 5 次但没有独立页面，建议创建 wiki/ai/rlhf.md

## 健康评分
- 链接：8/10（2 个失效链接已修复）
- 结构：9/10（1 个孤儿页面已补充到 index）
- 内容：7/10（存在重复概念和缺失页面）

已修改的文件：
- wiki/ai/transformer.md
- wiki/index.md
```

### 6. Git Commit（版本提交）

**触发方式：** 你说「提交」「commit」

AI 默认**不会自动提交**。每次大规模修改后 AI 会提醒你查看 `git diff`，确认无误后再手动提交。

**建议的 commit 惯例：**

```
init: 初始化知识库结构
ingest: 整理 Transformer 相关资料
query: 无需 commit（只读操作）
lint: 修复 3 个失效链接，补充 index
archive: 收录 fleeting notes 到 wiki
```

---

## 五、与 Claudian 配合使用

### 在 Obsidian 中使用

Claudian 是 Obsidian 内的 AI 助手。当你在 Obsidian 中打开这个项目后：

1. **打开对话**：在当前笔记中选中文字，直接对 Claudian 说指令
2. **上下文感知**：Claudian 自动知道你当前在哪个文件、选中了什么
3. **引用文件**：用 `@文件名` 引用其他笔记作为上下文

### 常用操作速查

| 想做什么 | 怎么说 |
|----------|--------|
| 保存一篇文章 | 「帮我把这篇文章保存到 raw/articles/」 |
| 整理一份资料 | 「ingest raw/inbox/xxx.md」 |
| 提问知识库 | 「总结一下我知道的关于 X 的内容」 |
| 收录临时笔记 | 「把这个笔记收录到 wiki」 |
| 检查知识库 | 「lint 一下知识库」 |
| 创建新页面 | 「在 wiki/ai/ 下创建一个关于 X 的页面」 |
| 比较两个概念 | 「比较 wiki 里 X 和 Y 的异同」 |

---

## 六、与 Claude Code / GLM CLI 配合使用

### 在终端中使用

对于批量操作或复杂任务，使用 Claude Code 或 GLM CLI：

```bash
# 进入项目目录
cd /Users/xingchenpeng/projects/dev/my-ai-knowledge-base

# 批量整理 raw/inbox/ 中的所有文件
claude "帮我 ingest raw/inbox/ 中的所有文件"

# 检查知识库健康状态
claude "按照 prompts/lint.md 检查知识库"

# 基于 wiki 回答问题
claude "按照 prompts/query.md 回答：我对 RLHF 了解多少？"
```

---

## 七、最佳实践

### 收集阶段

- ✅ 所有资料先进 `raw/inbox/`，定期整理归类到子目录
- ✅ 文件名加日期前缀，方便排序
- ✅ 网页文章保存时尽量保留原始 URL
- ✅ 资料不需要完美才放入 raw——先收集，后整理

### 整理阶段

- ✅ 每次只处理 1-3 个 raw 文件，避免一次处理太多
- ✅ 整理后检查 `git diff`，确认 AI 没有改写原始观点
- ✅ 如果 AI 的整理不满意，直接说「撤销这次修改」
- ✅ 观点冲突不要怕，标注清楚就好

### 维护阶段

- ✅ 每周做一次 lint 检查
- ✅ 定期清理 `raw/inbox/`（整理完的文件可以移到对应子目录）
- ✅ `wiki/index.md` 是知识库的「地图」，保持它准确
- ✅ 重要修改后及时 git commit，写清楚改了什么

### wiki 页面写作

- ✅ 页面标题用概念名，不用文章标题（用 `Transformer` 而不是「读 Attention Is All You Need 笔记」）
- ✅ 每个页面开头一句话说清楚这是什么
- ✅ 不确定的内容用 `[uncertain]` 标记，后续有资料再补充
- ✅ 多用 `[[wikilink]]` 链接相关页面，构建知识网络
- ✅ 底部列出 raw 来源，保证可追溯

---

## 八、文件关系图

```
你 ──手动──→ raw/inbox/          ← 收集任何感兴趣的东西
                  │
               归类到子目录
                  ↓
             raw/articles/        ← 按来源分类
             raw/papers/
             raw/books/ ...
                  │
              ingest 指令
                  ↓
              wiki/index.md ──→ wiki/ai/xxx.md   ← 长期知识页
                  │              wiki/coding/xxx.md
                  │              wiki/tools/xxx.md ...
                  │
              log.md            ← 记录每次变更
                  │
              git commit        ← 保存版本

notes/fleeting/ ──收录──→ wiki/  （仅在你要求时）
notes/daily/    （不会自动进入 wiki）
```

---

## 九、常见问题

### Q: 我应该把所有东西都 ingest 吗？

不需要。只有你真正想消化和长期保留的资料才需要 ingest。raw 里的东西可以一直放着，作为参考库。

### Q: wiki 页面写错了怎么办？

直接告诉 AI 修改，或者自己在 Obsidian 里手动编辑。每次修改都有 git 记录，随时可以回退。

### Q: notes/ 和 raw/ 有什么区别？

- `notes/` 是**你自己的想法**——灵感、待办、日记
- `raw/` 是**外部资料**——别人的文章、论文、视频
- notes 不会自动进入 wiki（除非你要求），raw 通过 ingest 流程进入 wiki

### Q: AI 整理的内容我不满意怎么办？

- 说「撤销这次修改」让 AI 回退
- 或者自己在 Obsidian 里手动调整
- 用 `git diff` 看清楚改了什么，不满意的文件用 `git checkout -- <file>` 回退

### Q: 知识库越来越大，怎么管理？

- 定期 lint 检查，保持结构健康
- wiki/ 子目录可以按需增加，不限现有分类
- 如果某个子目录页面太多，可以再加一级子目录
- `wiki/index.md` 是你的全局视角，定期维护它

---

## 十、关键文件速查

| 文件 | 作用 | 何时查看 |
|------|------|----------|
| [[CLAUDE.md]] | AI 助手的项目级规则 | 修改 AI 行为时 |
| [[wiki/index.md]] | 知识库全局索引 | 每次查询或整理前 |
| [[wiki/log.md]] | 操作变更日志 | 回顾做了什么时 |
| [[prompts/ingest.md]] | 资料整理模板 | 整理新资料时 |
| [[prompts/query.md]] | 知识查询模板 | 提问知识库时 |
| [[prompts/lint.md]] | 健康检查模板 | 维护知识库时 |
| [[README.md]] | 项目简介 | 给别人看或自己回顾时 |
