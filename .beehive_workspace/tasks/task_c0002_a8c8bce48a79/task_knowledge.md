# Task knowledge

<!-- METADATA:SESSION=1 -->

## Session 0
- 目标文档为 `README.md`；仓库现有文档规范要求运行 `git diff --check`，并复核 Markdown 标题层级、列表格式和链接目标。
- 代码与任务状态文件均提交到任务分支；PR #306 目标为 `master`，保持开放，不自行合并。
- 2026-12-04 文档构建检查通过：`git diff --check` 退出码为 0；新增内容仅一个正文段落，没有新增或修改标题、列表及链接。

## Session 1
- 正式集成前确认 PR 身份、开放状态及合并条件；本次使用主管授权的 squash merge，不直接推送 `master`。
- 收口状态文件与 Session 1 记录随同一任务分支交付；个人知识库路径为空，未编辑其他知识文件。
- 当前托管 CLI 的 `gh pr edit` 因 Projects classic GraphQL 报错未生效；改用 `gh api --method PATCH` 更新 PR 说明已成功。
