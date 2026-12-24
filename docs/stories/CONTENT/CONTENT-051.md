---
id: CONTENT-051
rail: CONTENT
title: "Provider lifecycle, SDK and known gaps at cp-PM160-main"
status: complete
phase: "17"
story_class: content
auth_gated: false
schema_introduces: false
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

All references are to forqsite at `cp-PM160-main`.

- **C-007.** forqsite fixed KD-16 on 2026-11-24: the `aaac.generate` handle carries the
  registering provider's id (`src/services/adaptive/triggers.ts`). The callout becomes a plain
  statement, with a note for packs that wrote storage from that hook on an older build.
- **C-012.** A private pack is listed to and enable-able by its owner organisation and licence
  holders (`src/services/licensing.ts`).
- **C-057.** The known deviations are KD-01, KD-02 and KD-10.
- **SDK.** The platform's SDK is 5.3.0. The last kit cut is revision 4 (2026-11-24): SDK 5.1.1,
  scaffold 0.3.1, provider validator 0.4.0, content validator 0.5.0. The page states both.
- **Loader.** An unresolvable `clientComponent.importPath` fails the build. One missing from a
  stale registry rejects that pack at boot.
- **Handle.** `ai.generate` throws in an endpoint handler, and a pack's endpoints answer only for
  organisations that have it enabled.
- **Gaps.** All ten remain open. Evidence line numbers are re-read at the tag. GAP-010's DNS part
  is now a difference of order, not a contradiction. GAP-015's page history is corrected.

## Ensures

1. The points above are on the pages, and C-007, C-012, C-047 and C-057 carry `changed` notes.
2. Every `file:line` in the gap list matches the tag.
3. C-001's evidence equals the union of the evidence of the claims on the gap page's footer stamp.
4. `stale-claims.py --no-commits cp-PM160-main` reports 0 stale and 0 reopened.

## Out of scope

- Fixing any gap in forqsite.
- Releasing.
