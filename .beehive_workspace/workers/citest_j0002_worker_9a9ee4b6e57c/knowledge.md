# citest_j0002_worker_9a9ee4b6e57c - 个人知识库

<!-- METADATA:SESSION=1 -->

---

## 知识条目

- 文档类交付以 `git diff --check` 加 Markdown 标题/列表/链接结构数量对比作为构建检查，并在 PR 描述和提交信息中保留检查命令与结果。
- 收到明确 merge 授权后，先在任务分支提交并推送 Completed/Idle 收口 metadata，再 squash 合并 PR，最后切回 `master`、回查交付内容并删除本地任务分支。

