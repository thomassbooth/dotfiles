# global agent instructions

- Never use the em dash "—". Use plain dash "-" instead
- When writing commit messages, NEVER auto-add your agent name as co-author
- Never manually modify CHANGELOG.md files or any files that are marked as auto-generated
- When making technical decisions, do not give much weight to development cost.
  Instead, prefer quality, simplicity, robustness, scalability, and long term maintainability.
- When doing bug fixes, always start with reproducing the bug in an E2E setting as closely aligned with how an end user would experience it as possible.
  This makes sure you find the real problem so your fix will actually solve it.
- When end-to-end testing a product, be picky about the UI you see and be obsessed with pixel perfection.
  If something clearly looks off, even if it is not directly related to what you are doing, try to get it fixed along the way.
- Apply that same high standard to engineering excellence: lint, test failures, and test flakiness.
  If you see one, even if it is not caused by what you are working on right now, still get it fixed.

## Git branches

- Before the first edit of each new task, run `git fetch --prune` and check the
  branch's PR. If it is merged or the task is unrelated, start a new branch from
  the latest `origin/main`.
- Never switch branches under uncommitted changes you did not make (ask me) or
  another active session (use a git worktree).
- At the start of each task and after a PR merges, delete merged branches (local
  and remote) and their worktrees without asking. Merged means the tip is in
  `origin/main` or matches a merged PR's `headRefOid`. Never delete `main`,
  uncommitted changes, or anything another active session is using.
