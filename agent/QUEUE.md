# BrawlRecompiled — work queue

Last updated: 2026-11-21 (first sweep, master @ 78f4b47)

## 1. No CI runs in this repo
- **Goal:** get the runtime unit tests running on GitHub so every push is checked.
- **Evidence:** the repo has no root `.github/` folder. There is a workflow at `wiicompiled/.github/workflows/recomp-test.yml`, but GitHub only runs workflows from the root `.github/workflows/`, so it never runs. `gh run list` shows no runs.
- **First step:** write a plan in `agent/PLANS/` for which tests in `wiicompiled/runtime/tests/` can build without game files.
- **Size:** M. Plan first; a draft PR only if the plan works and the remap guard is untouched.

## 2. Remap guard and full build can only run on Mark's PC
- **Goal:** each sweep checks the remap guard.
- **Evidence:** `wiicompiled/projects/brawl/tools/build_modules.py` needs the game's DOL and module files (`sys.argv[1:6]`), and those are not in the repo (and must never be).
- **First step:** run sweeps on Mark's PC, where the game files are.
- **Size:** S once the schedule runs on the PC.
