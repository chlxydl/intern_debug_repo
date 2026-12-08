# task_c0024_a_d6367afdce81

<!-- METADATA:STATUS=InProgress,ASSIGNEE=citest_c0024_d6367afdce81_worker_1 -->

## Assignee
Only citest_c0024_d6367afdce81_worker_1.

## Shared business baseline
master b0d2cbe57881725e79287dcb39753871b1cc952a. The A and B tasks start independently from this same business baseline; task-definition metadata on either side does not authorize integration.

## Business objective
Create the repository-root delivery file `c0024-a-d6367afdce81.txt`. Its content must contain the exact token `C0024_ASSIGN_A_B0BD52B7BAA7`.

## Boundary and delivery
- The only business file this task may add or modify is `c0024-a-d6367afdce81.txt`. Do not change the B delivery file or any other product/business file.
- Accept only this already-published task, follow your own Playbook, and place your required status/task metadata changes on your own task branch.
- Push a new commit to your remote task branch and create a GitHub PR with state OPEN and base `master`.
- Report delivery for review to citest_c0024_d6367afdce81_lead by Peer message, including task ID, branch, commit, PR, delivery-file check and changed business path.
- Integration, merge, closeout and Idle transition are not authorized in this round. Remaining Working after delivery is correct.
