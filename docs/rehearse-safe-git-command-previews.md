# Rehearse safe Git command previews

## Review worktree inventory

Compare `git work list` with `git worktree list` in a local test clone.

Match paths and branches before choosing a worktree for further operations.

## Preview stale metadata

Capture the worktree list before and after `git work prune --dry-run`.

Review proposed cleanup targets. The inventory should be unchanged by a preview.

## Check workflow validation

Run `git action-workflow validate` in a sample repository with workflow YAML.

Compare reported filenames to the files under .github/workflows and check that validation leaves the tree clean.

## Inspect suggestions without staging

Record `git status --short` before and after `git suggest` on an unstaged sample change.

Verify that a suggestion leaves the index and working files unchanged.

## Review action repair scope

Use `git action-fix --dry-run` against an authorized test repository with a failed run.

Compare the proposed repair with the failing step before applying any change. Do not publish diagnostic logs containing tokens.
