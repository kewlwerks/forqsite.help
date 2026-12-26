---
id: CONTENT-052
rail: CONTENT
title: "Release against cp-PM160-main (or the newest checkpoint at run time)"
status: complete
phase: "17"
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

The operator runs this from their own checkout, because it needs `scripts/deploy.env` and ssh.
It runs on `main` after CONTENT-050 and CONTENT-051 have merged.

## Requires

- CONTENT-050 and CONTENT-051 are merged to `main`, and the working tree is clean.
- `FORQSITE_CLONE` points at a forqsite clone that has the target tag.

## Instructions

1. `scripts/release.sh cp-PM160-main` is the dry run. Read the per-claim table and the evidence
   changes.
2. If a newer `cp-PM<n>-main` tag exists by then and its check is clean, it may be used instead.
   If its check is stale, release `cp-PM160-main`.
3. `scripts/release.sh --yes cp-PM160-main` releases.

## Ensures

1. Every stamp on both pages names the release commit.
2. The drift check exits 0 against the live site.

## Evidence

Released 2026-12-25 against `cp-PM161-main` (`58f8d97c`) under step 2, because its check was clean
(84 claims, 0 stale, 0 reopened). The commands run were `release.sh --dry-run cp-PM161-main`
and `release.sh --yes cp-PM161-main`. Release commit `f13ed0d`, tag `rel-58f8d97c`. The drift check
reported the served bytes match the ref for both bundles.
