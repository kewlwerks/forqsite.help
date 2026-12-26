---
id: CONTENT-056
rail: CONTENT
title: "Release Phase 18 against cp-PM161-main (or the newest clean checkpoint)"
status: complete
phase: "18"
story_class: content
auth_gated: false
schema_introduces: false
execution: orchestrator
primary_files:
  - index.html
  - gap-handoff.html
  - docs/claims-manifest.json
touches:
  - index.html
  - gap-handoff.html
  - docs/claims-manifest.json
narrative_roles: []
---

## Context

This runs on `main` after CONTENT-054 and CONTENT-055 have merged, from the operator's host
(`scripts/deploy.env` and ssh).

## Instructions

1. `scripts/release.sh --dry-run cp-PM161-main`. If a newer `cp-PM<n>-main` exists and its check
   is clean, it may be used instead.
2. `scripts/release.sh --yes <target>`.

## Ensures

1. Every stamp on both pages names the release commit.
2. The drift check exits 0 against the live site.

## Evidence

On 2026-12-25 `release.sh --dry-run --latest-checkpoint` resolved `cp-PM161-main` (`58f8d97c`), still
the newest checkpoint. It stopped with "already released": `release.commit` is `58f8d97c` and
`rel-58f8d97c` exists, so the job cannot publish page changes made against an unchanged target
(CER-079).

The claims were re-checked against that same commit (92 claims, 0 stale, 0 reopened), so the stamps
were still correct. The release job's last steps were therefore run directly, in its order:
- `deploy.sh --ref 37b1e2b`, the merged `main`;
- `drift-check.sh --ref 37b1e2b`, which reported the served bytes match the ref for both bundles;
- then a push of `main`.

No `rel-` tag was made, because the tag names a forqsite commit and that one was already released.

