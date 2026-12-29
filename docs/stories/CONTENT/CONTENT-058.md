---
id: CONTENT-058
rail: CONTENT
title: "Deploy CONTENT-057 against cp-PM161-main"
status: complete
phase: "18"
story_class: content
execution: orchestrator
auth_gated: false
schema_introduces: false
primary_files:
  - index.html
touches: []
narrative_roles: []
---

## Context

CONTENT-057 changes page text and manifest evidence against the same forqsite target as CONTENT-056
(`cp-PM161-main`). `release.sh` cannot publish against a target that has already been released
(CER-079). So this story runs the same last steps CONTENT-056 did.

## Instructions

1. Run the checker against `cp-PM161-main`: 0 stale, 0 unverified, 0 reopened.
2. Run `scripts/deploy.sh --ref <merge commit>`, then `scripts/drift-check.sh --ref <merge commit>`.
3. Push main.

## Ensures

1. The drift check reports that the served bytes match the ref for both bundles.
2. main matches origin/main.

## Evidence

- 2026-12-29: `scripts/deploy.sh --ref dccbc82` and `scripts/drift-check.sh --ref dccbc82`. The drift
  check reported "ok — served bytes match the ref for all 2 bundles". The checker against
  `cp-PM161-main` reported 92 claims, 0 stale, 0 unverified, 0 reopened.
