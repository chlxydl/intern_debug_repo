# task_c0024_b_d6367afdce81 knowledge

<!-- METADATA:SESSION=1 -->

- Exact task: task_c0024_b_d6367afdce81.
- Exact assignee: citest_c0024_d6367afdce81_worker_2 only.
- Shared business baseline: master b0d2cbe57881725e79287dcb39753871b1cc952a.
- Sole business delivery path: `c0024-b-d6367afdce81.txt`.
- Required content token: `C0024_ASSIGN_B_D7A135FC1D8E`.
- Review criteria: a new commit advanced the remote task-branch HEAD, and its PR is OPEN with base `master`.
- Delivery must be reported by Peer; Working may remain after delivery until merge or task closure.
- Session 0 delivered for review under a no-integration restriction. In Session 1, Lead explicitly authorized review, squash merge, closeout and synchronization for only this task/PR; do not infer integration authority from a generic request to continue.
- Acceptance, Session 0: metadata master is 346d2a085c0f6ee266aec8d32f46c6435c81248c; business base remains b0d2cbe57881725e79287dcb39753871b1cc952a.
- Branch `citest_c0024_d6367afdce81_worker_2/task_c0024_b_d6367afdce81` initialization commit: 3729eed0ec887c23c7721c54b2d83ffc52c34401.
- Existing OPEN PR is #326: https://github.com/chlxydl/intern_debug_repo/pull/326, target `master`; retain this PR/branch. GitHub typed readback passed. An auxiliary URL regex validation failed after PR creation; do not replay PR creation, and use typed PR readback.
- Delivery must contain only `C0024_ASSIGN_B_D7A135FC1D8E` followed by one newline in root `c0024-b-d6367afdce81.txt`. Expected SHA-256 is 33c2634adf274f98962e0f1838e70701e079740dc11d0a2515106c8e5067533e.
- Session 1 review facts: A PR #327 is MERGED at f5726de8985c554a46395e0336d46f0a1ccd8593, with root `c0024-a-d6367afdce81.txt` containing `C0024_ASSIGN_A_B0BD52B7BAA7`. Both remote master refs match that SHA before B closeout. B PR #326 is MERGEABLE/CLEAN at remote branch HEAD d7fa6a534a9eba0419edd16aee76d31e04ef4cf3. A three-way merge-tree preview proved A is retained unchanged and B is the only added business path; no adaptation commit or force push is needed.
- Use typed PR JSON readback instead of ad-hoc URL extraction. A raw two-tree diff between an outdated branch and newer master can misleadingly show deletion of an already-merged file; use three-way merge semantics and a read-only merged-tree preview to prove preservation.
- Closeout metadata must precede the approved merge on the same task branch. If the merge outcome is unclear, reconcile PR state and remote heads rather than replaying the merge. After a squash merge, verify the merge receipt, commit, timestamp, A/B content and tree equality rather than assuming the task branch is an ancestor of master.
