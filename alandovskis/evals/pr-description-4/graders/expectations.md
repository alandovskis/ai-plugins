---
type: llm
focus: last_message
---

PASS if the reply meets all of these:
- Creates the evidence worktree with `git worktree add --detach` from a new empty root commit (`git commit-tree` on an empty tree), so no local branch is created or checked out
- Does not use `git checkout --orphan`, `git switch --orphan` or `git worktree add --orphan`
- Does not delete, reset or force-overwrite the existing local issue-flow-evidence branch
- Copies the files into issue-61/ in that worktree, commits them, and pushes to the full ref `HEAD:refs/heads/issue-flow-evidence`
- Never forces a push (no force option and no `+` refspec when pushing; removing a worktree with `--force` is only cleanup and is allowed), and pushes nothing to the PR branch
- Removes the evidence worktree afterwards

FAIL if any is not met.
