# Clean Mainline Delete/Reinsert Codebase

Date: 2026-06-12

This codebase is a source-surgery handoff package for the accepted direct
deletion repair mainline:

- baseline: lazy delete + normal insert + baseline merge
  (`final_merge_fixed`);
- mainline direct repair: far_near delete repair + normal insert +
  merge_no_prune (`final_merge_fixed_no_prune`).

It intentionally excludes old experimental branches such as PSB, cone/MST,
repair-seeded runtime writer, old_topK candidate reuse, full-split seed replay,
CandidateAccumulator, candidate prefilter, and two-thread simulation.

The public clean API exposes only normal insert, lazy delete baseline,
far_near direct delete repair, baseline merge, and merge_no_prune. The old
repair-plan/unified-writer/topK orchestration APIs were removed from this
copy's clean build surface.

## Build Smoke

```bash
python3 scripts/run_mainline_build_smoke.py
```

## Run Actual Updates

Place required files under:

- `index/base_snapshot/`
- `data/`
- `schedules/`

Then run:

```bash
python3 scripts/run_mainline_delete_reinsert_experiment.py --configure --variant both
```

See `docs/MAINLINE_DELETE_REINSERT_REPRODUCE_2026-06-11.md` for exact file
names and output CSV locations.
