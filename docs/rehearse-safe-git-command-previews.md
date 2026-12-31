# Rehearse safe Git command previews

## Review worktree inventory

Compare `git work list` with `git worktree list` in a local test clone.

Match paths and branches before choosing a worktree for further operations.

## Preview stale metadata

Capture the worktree list before and after `git work prune --dry-run`.

Review proposed cleanup targets. The inventory should be unchanged by a preview.
