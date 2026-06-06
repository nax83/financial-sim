# Fix Main Branch Divergence

## What changed
Local `main` had accidental duplicate root-history commits and had diverged from `origin/main` even though the repo should have been following remote `main`.

**Plain English:** local branch history was wrong, so Git showed `ahead 4, behind 15`.
**This answers the question:** why `git pull` or branch tracking would look broken even with no working-tree changes.

The repair:
- preserved old local tip in `backup-pre-fix-main-divergence`
- repointed local `main` to `origin/main`
- verified divergence count is now `0 0`

## Why
Remote `origin/main` contained the real project history and newer portfolio/PDF-parser work. Local `main` only contained four older commits with matching subjects but different hashes, which indicates accidental forked history rather than intentional local work.

## Files affected
- `agent-planning/fix-main-branch-divergence.md` — repair plan
- `docs/git-branch-repair/fix-main-branch-divergence.md` — repair record

## Known limitations
This does not remove backup branch `backup-pre-fix-main-divergence`. It remains available if old local history needs inspection.
