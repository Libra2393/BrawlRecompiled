# BrawlRecompiled — work queue

Last updated: 2026-11-21 (first sweep, master @ 78f4b47)

## 1. No CI runs in this repo
- **Goal:** get the runtime unit tests running on GitHub so every push is checked.
- **Evidence:** the repo has no root `.github/` folder. There is a workflow at `wiicompiled/.github/workflows/recomp-test.yml`, but GitHub only runs workflows from the root `.github/workflows/`, so it never runs. `gh run list` shows no runs.
- **First step:** write a plan in `agent/PLANS/` for which tests in `wiicompiled/runtime/tests/` can build without game files.
- **Size:** M. Plan first; a draft PR only if the plan works and the remap guard is untouched.

## 2. Full build is not run by the sweeps
- **Goal:** know if the full game build still works.
- **Evidence:** the build needs the PAL disc (`Downloads/Super Smash Bros. Brawl PAL.rvz`, 7.3 GB), about 1 GB of RAM per translated shard, and hours of compile time. The sandbox on Mark's PC has 3 GB of RAM and 8 GB of disk, so it cannot run the build.
- **First step:** Mark runs `wiicompiled/projects/brawl-pal/tools/build-pal-linux.sh` himself when he wants a real build. The sweeps never fake a build result.
- **Size:** S (Mark's choice when to run it).

Remap guard: now checked every sweep without the disc (see AGENT.md). First run 2026-11-21 on `pal-rsbp01`: 851 addresses from log, 0 not in log. PASS.
