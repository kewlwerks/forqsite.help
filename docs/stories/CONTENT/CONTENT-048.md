---
id: CONTENT-048
rail: CONTENT
title: "Release against cp-PM124-main (or the newest checkpoint at run time)"
status: complete
phase: "16"
story_class: content
execution: orchestrator
auth_gated: false
schema_introduces: false
primary_files:
  - docs/claims-manifest.json
touches:
  - docs/claims-manifest.json
  - index.html
  - gap-handoff.html
  - docs/phases/phase-16.md
narrative_roles: []
---

## Context

CONTENT-044 to CONTENT-047 left the manifest with 0 stale claims and 0 reopened records at
`cp-PM124-main`. This story moves the pin and publishes, using the existing attended release job
(`docs/architecture.md` § Release job).

If the operator's clone has a newer `cp-PM<n>-main` tag by the time this runs, use
`--latest-checkpoint`. First run `stale-claims.py --no-commits` at that tag. If anything is stale
there, stop and report it. Do not widen this story to fix it.

## Requires

- CONTENT-044 to CONTENT-047 are merged. The tree is clean on `main`, and `main` is pushed.
- `scripts/deploy.env` is present on this host. It is the production deploy configuration.
- The operator has fetched forqsite into the clone that `FORQSITE_CLONE` names.

## Ensures

1. A dry run, `scripts/release.sh cp-PM124-main`, completes without refusal, and its predicted
   result counts are recorded.
2. The operator runs `release.sh --yes`, and it:
   - commits the restamp;
   - tags `rel-<short sha>`;
   - deploys;
   - passes the drift check;
   - pushes.
3. After the release, the live provenance sidecar names the release commit. Every stamp reads
   `kewlwerks/forqsite@<new short sha>`.
4. `docs/phases/phase-16.md` gains a "What happened" section with these figures, written as in
   Phase 15: the counts, the tag, and any deviation.

## Instructions

- The `--yes` run is the operator's to start. It deploys to production and pushes. Present the
  dry-run output and the exact command, then wait.
- Never quote a forqsite commit subject in a tracked file.

## Tests

```bash
FORQSITE_CLONE=<clone> python3 scripts/stale-claims.py --no-commits cp-PM124-main   # 0 stale, 0 reopened
FORQSITE_CLONE=<clone> bash scripts/release.sh cp-PM124-main                       # dry run
```

## Out of scope

- Any content change.
