---
id: CONTENT-049
rail: CONTENT
title: "Fix CONTENT-047 review findings: valid Caddyfile, TXT caching note, GAP-012 link, C-005 evidence"
status: complete
phase: "16"
story_class: content
auth_gated: false
schema_introduces: false
primary_files:
  - index.html
touches:
  - index.html
  - gap-handoff.html
  - docs/claims-manifest.json
narrative_roles: []
---

## Context

The CONTENT-047 review passed with one MEDIUM finding and four LOWs (2026-11-19). The orchestrator ran
`caddy validate` (stock `caddy` image, `--network none`) on the Step 4 Caddyfile from the
Production install route.

1. **MEDIUM: the Step 4 Caddyfile is not valid.**
   - What fails: the one-line `tls { dns <your-dns-provider> }` in the `*.sites.yourdomain.com`
     block. `caddy validate` reports `Unexpected next token after '{' on same line` (line 11).
     The line predates Phase 16. The route now tells readers to run `caddy validate` right after
     pasting the block, so they hit the failure at once.
   - What passes: with the `tls` block split across lines, and the placeholders replaced by
     validatable values, the whole file reports `Valid configuration`. That includes
     `on_demand_tls`, the `@media`/`@signed` handles and the `https://` catch-all.
   - The fix: write the block as
     ```
     tls {
       dns <your-dns-provider>   # wildcard cert needs DNS challenge
     }
     ```
     and fix any other one-line `{ … }` block on the page in the same way.
2. **LOW: the TXT caching sentence.** In the Custom domains section, "can hold up verification
   for 15 minutes or more" takes forqsite's runbook 900 s figure, which is one deployment's DNS
   zone negative-caching time. Reword it as the general rule: a check made before the TXT record
   exists can be cached as a negative answer for the zone's negative-caching TTL, so publish the
   record first. State no number.
3. **LOW: the GAP-012 link.** Spec item 8 of CONTENT-047 asked for a link from GAP-012 to the
   Content doctor section. Add it to the GAP-012 entry in `gap-handoff.html`, pointing at
   `index.html` with the Operations route hash already used by the pipeline ledger link.
4. **LOW: C-005 evidence.** The claim names both template actions, but its evidence cites only
   the promote action's message. Add a `src/app/…/pages.ts` literal at `cp-PM124-main` from
   `createPageFromTemplateAction`'s refusal ("No page was created…"). Confirm it with `git grep -F`.
   The quote is unchanged.

The fifth LOW, new stamps reading `afed86a7`, is resolved by CONTENT-048's restamp. It needs no
edit.

## Requires

- CONTENT-047 is merged.

## Ensures

1. The Step 4 Caddyfile, extracted from the template with placeholders substituted
   (`dns <your-dns-provider>` → `issuer internal`, hosts → `example.com` names), passes
   `caddy validate --adapter caddyfile` in the stock caddy image. Record the command and its
   output in the hand-back. Any other Caddyfile block on the page passes the same way.
2. No "15 minutes" (or 900 s) wording remains in the Custom domains section.
3. The GAP-012 entry on the rendered `gap-handoff.html` links to the Content doctor section, and
   the link resolves in a headless render.
4. C-005 carries the `pages.ts` evidence literal. `stale-claims.py --no-commits cp-PM124-main`
   reports 0 stale and 0 reopened.
5. Both bundles verify, and the selftests pass.

## Instructions

These are as in CONTENT-044. Run `docker run --rm --network none` with the locally available
`caddy` image. Never pull an image or reach the network for this.

## Tests

The same block as CONTENT-044, plus the `caddy validate` run in Ensures 1.

## Out of scope

- Any other content.
- Releasing.
