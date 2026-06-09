# My AI Knowledge Base Instructions

本项目是我的 Obsidian + Claudian + Claude Code/GLM 本地优先知识库。

当前项目根目录：
/Users/xingchenpeng/projects/dev/my-ai-knowledge-base

优先使用 karpathy-llm-wiki skill 的工作流：
- raw/ 是原始资料层
- wiki/ 是长期知识层
- wiki/index.md 是全局目录
- wiki/log.md 是操作日志

本项目额外规则：
1. 不要把 notes/ 里的临时笔记自动编译进 wiki/，除非我明确说「收录」「ingest」「保存到 wiki」。
2. raw/ 中的资料可以清理格式噪音，但不要改写观点。
3. wiki/ 中的页面要写成长期知识页，而不是单篇文章摘要。
4. 新资料进入时，优先更新已有页面；只有出现新概念时才创建新页面。
5. 如果新资料和旧页面冲突，要保留冲突并注明来源，不要强行合并观点。
6. 回答「我知道什么」「总结」「比较」类问题时，先读 wiki/index.md，再读相关 wiki 页面。
7. 除非我明确要求，不要修改 .obsidian/、.claude/、.agents/、.git/、.gitignore。
8. 不要修改 .claude/skills/ 和 .agents/skills/ 中的外部 skill 文件。
9. 批量修改前先给计划。
10. 每次 ingest 后更新 wiki/index.md 和 wiki/log.md。wiki/log.md 的条目按时间**倒序排列**（最新的在最前面）。
11. 每次大规模修改后提醒我查看 git diff。
12. 默认用中文回答和编写 wiki 页面，必要英文术语可以保留英文。
13. 每个重要结论都要能追溯到 raw/ 或已有 wiki 页面。
14. 不确定的内容要标记为 [uncertain]，不要伪造来源。
15. 不要自动提交 git commit，除非我明确要求。
