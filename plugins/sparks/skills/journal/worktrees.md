# Worktrees and Branch Cleanup

Read when work moves into a git worktree, or when a branch that tracks journal files is about to merge.

## Worktrees

The journal never lives inside a worktree: removing the worktree would take it along, and gitignored journal files escape every removal safety check. Its real home is the main checkout's `docs/journals/<feature>` or, when the project's conventions name one, a journal directory outside every checkout. Check the journal's Working Notes and the project's kickoff skill.

Link the journal into the worktree as part of worktree setup:

```bash
mkdir -p <worktree>/docs/journals
ln -s <main-checkout>/docs/journals/<feature> <worktree>/docs/journals/<feature>
```

The link is for reading. Checkpoint writes go to the journal's real path directly, because a write-isolation guard judges a write by where it lands and refuses a link that leads out of the worktree. When the real path itself is refused because the journal lives in the guarded main checkout, exit the worktree, checkpoint from the root and re-enter.

Never copy journal files into a worktree and never hardlink them: a copy forks the record at once, a hardlink on the first rename-style write.

## Branch Cleanup (Pre-Merge)

Before a feature branch merges, tracked journal files leave the tree as the last step:

```bash
git rm --cached journal*.md
# or if under docs/journals/<feature>/
git rm --cached docs/journals/<feature>/journal*.md
```

The removal is committed with the branch's pre-merge work, on the user's word. A journal directory that is gitignored and was never tracked needs no cleanup.
