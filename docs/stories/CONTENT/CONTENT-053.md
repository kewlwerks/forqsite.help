---
id: CONTENT-053
rail: CONTENT
title: "Forms export of Inbox and Spam posts, at cp-PM161-main"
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

forqsite tagged `cp-PM161-main` after this phase was planned. The checker reports 0 stale and
0 reopened against it, so CONTENT-052 can release against it. One operator-facing change in
PM161 is not on the site: the Forms page's CSV export (forqsite Story CTA-027, commit
`1f1a5810`). The site has never described the export, and the Spam folder section now needs it,
because the export is the in-app way to carry Spam folder posts off the platform.

All references are to forqsite at `cp-PM161-main`. The source of truth is the "CSV export
(Story CTA-027)" paragraph in `docs/architecture.md`, with `src/app/actions/submissions.ts`,
`src/services/content/submissions.ts` and `src/components/forms/ExportCsvButton.tsx`.

## Instructions

Add one short paragraph to the Operations route's "Form spam filter" section (after the
"Not spam" paragraph, or after the settings list if that reads better). It states, in the
page's voice:
- the Forms page has an export that downloads a CSV of the site's stored posts, from the
  Inbox, the Spam folder, or both (Inbox and Spam), newest first;
- the control shows when the Inbox or the Spam folder holds posts, and needs `inbox:view`;
- the file carries each post's folder, origin, spam score and the signals that fired; the
  visitor's IP address is never included;
- above 20,000 posts in the chosen folder the export is refused with the count, and no file
  is produced, so a file is never cut short;
- it covers posts stored in the site's Inbox, not form block posts a pack keeps in its own
  storage.

Verify each point against the tag before writing it; drop or correct any that the code does
not bear out. Edit through `scripts/bundle-template.py`. Add one manifest claim (next free id)
with evidence symbols from the files above, `result: "added"`, and a note dated the build day
naming `cp-PM161-main`, on the stamp the section's other claims use.

**Gap evidence re-pin.** The Phase 17 review found that the gap page's content doctor evidence,
`docs/operator-runbook.md:3810-3842`, moved to `3843-3874` at `cp-PM161-main` (33 lines were
added above it). Re-pin it in `gap-handoff.html`, and anywhere else it is cited, through
`bundle-template.py`. No other gap citation moved.

## Ensures

1. The paragraph is on the page, and every point in it matches forqsite at `cp-PM161-main`.
2. The new claim is in `docs/claims-manifest.json`, and its quote appears verbatim in the page.
3. `stale-claims.py --no-commits cp-PM161-main` reports 0 stale and 0 reopened, and the new
   claim reads `holds` or `untouched`.
4. The gap page cites `docs/operator-runbook.md:3843-3874` for the content doctor, and no
   copy of `3810-3842` remains.
5. All `scripts/*-selftest.sh` pass and `bundle-template.py verify` passes on both bundles.

## Out of scope

- Restamping or releasing (CONTENT-052).
- The partner and clear-org runbook changes in PM161: they are operator-internal, not
  self-hoster content.
