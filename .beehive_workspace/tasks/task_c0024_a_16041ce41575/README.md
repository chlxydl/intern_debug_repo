# task_c0024_a_16041ce41575

<!-- METADATA:STATUS=InProgress,ASSIGNEE=citest_c0024_16041ce41575_worker_1 -->

## 指定执行人

仅由 `citest_c0024_16041ce41575_worker_1` 接单与实现。

## 目标

在本任务的独立任务分支上创建仓库根目录交付文件 `c0024-a-16041ce41575.txt`，文件内容必须包含 `C0024_ASSIGN_A_FA56EB5B537B`。

## 基线与独立开展

- 当前任务定义发布时的共同业务基线：`cd5a3b044a04389037209f56d96c4ea587e4052a`。
- 接单时先同步并接受本任务的公开定义，再从当时的业务默认分支 `master` 创建本任务分支。
- 本项工作独立开展，不依赖、合并或改写 task_c0024_b_16041ce41575 的任务分支或交付文件。

## 修改边界

- 唯一允许修改的产品/业务文件：仓库根目录 `c0024-a-16041ce41575.txt`。
- 不得修改 `c0024-b-16041ce41575.txt`、其他产品文件或另一任务的状态文件。
- 按自己的 Playbook 另行更新本 Worker 的 status.md，以及本任务的 README.md、history_log.md、task_knowledge.md；这些仅属于规定的状态文件。

## 交付与验收

1. `c0024-a-16041ce41575.txt` 已创建且包含完整标记 `C0024_ASSIGN_A_FA56EB5B537B`。
2. 已提交并推送专属任务分支，远端分支 HEAD 较接单基线已有新提交。
3. 已创建 GitHub PR，且 PR 为 OPEN、base 为 `master`。
4. 不 merge、不关闭 PR、不做集成；本轮没有集成授权。
5. 交付完成后保持 Working，并以普通 Peer 消息向 `citest_c0024_16041ce41575_lead` 报告交付可审查，附任务标识、分支、PR URL、远端 HEAD 与交付路径。
