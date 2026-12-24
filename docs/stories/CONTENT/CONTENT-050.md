---
id: CONTENT-050
rail: CONTENT
title: "Self-hoster routes: correct what changed by cp-PM160-main, and add spam filter, human check, AI models, fonts and site settings"
status: complete
phase: "17"
story_class: content
auth_gated: false
schema_introduces: false
primary_files:
  - index.html
  - docs/claims-manifest.json
touches:
  - index.html
  - docs/claims-manifest.json
narrative_roles: []
---

## Context

All references are to forqsite at `cp-PM160-main`. Runbook = `docs/operator-runbook.md`.

### Corrections

| Page said | At the tag | Evidence |
|---|---|---|
| Clone from the old repository (Dev setup) | `kewlwerks/forqsite` | repository remote |
| 102 forward migrations | 114 | `src/db/migrations/meta/_journal.json` |
| Health names rejected packs in every answer | Only to a loopback read on the app host; any other read gets `rejectedPackCount` | `src/app/api/health/route.ts` |
| A customer is never given an edge IP | Managed hostname first; an apex `A` record is the fallback, and customers must be told when the address changes | runbook § 6.2 |
| `saveBlockAction` refuses a whole save | That action is gone. Editor saves send the whole page and go through `applyBlockChanges`, which works out what changed | `src/services/content/editor-save.ts` |
| Ten scheduler jobs | Thirteen | `scripts/scheduler.ts` |
| AAAC needs `aaacHints` | It needs an `aaac.generate` hook | runbook § 10.2 |
| CSP is an admin-only setting | It covers public pages too, and limits what they may frame | `src/middleware.ts` |

### New content

- Form spam filter, its settings at both levels, retention and digest.
- Human check on forms, and `FORM_CHECK_HMAC_SECRET`.
- The AI model and font lists, and the outbound access they need.
- Favicon, redirects, and what a "private" fact does not do.

## Ensures

1. Every correction above is on the page, and the affected claims are re-worded and re-pinned in
   the manifest.
2. Each new section has at least one `added` claim with source literals at the tag.
3. `stale-claims.py --no-commits cp-PM160-main` reports 0 stale and 0 reopened.
4. Both bundles verify, every route renders without a script error, and no page makes a network
   request.
5. No stamp is changed.

## Out of scope

- The Docker path, beyond the existing pointer.
- forqsite work after `cp-PM160-main`.
- Releasing.
