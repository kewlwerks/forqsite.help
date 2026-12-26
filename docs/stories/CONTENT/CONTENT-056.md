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
