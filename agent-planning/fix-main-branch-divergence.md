# Plan: fix main branch divergence

## Goal
Repair local `main` so it matches `origin/main` instead of keeping accidental duplicate root-history commits that make the branch permanently divergent.

## Slices
- [x] inspect divergence and preserve current local tip in backup ref
- [x] repoint local `main` to `origin/main` and verify clean tracking state
- [x] document branch repair for future agents
