---
id: CONTENT-046
rail: CONTENT
title: "Known gaps: close GAP-009 and GAP-014, rewrite GAP-012 and GAP-013, re-pin GAP-004, and add the gaps the sweep found"
status: complete
phase: "16"
story_class: content
auth_gated: false
schema_introduces: false
primary_files:
  - gap-handoff.html
  - docs/claims-manifest.json
touches:
  - gap-handoff.html
  - index.html
  - docs/claims-manifest.json
  - README.md
narrative_roles: []
---

## Context

All references are to forqsite at `cp-PM124-main`. The gap list is on both pages: the Known
gaps table in `index.html`, and the full writeups in `gap-handoff.html`.

| Gap | Action | Evidence |
|---|---|---|
| GAP-003 supervision | Keep it. Refresh the evidence line numbers: no unit, ecosystem or pm2 file exists in the tree, and runbook `:1551` still says `pm2 restart forqsite` | ls-tree; `package.json:46`; `scripts/dev.sh:41` |
| GAP-004 (closed) | Stays closed. Re-pin C-024's Caddy evidence to `reverse_proxy forqsite@@FORQSITE_RING@@_a:3000 forqsite@@FORQSITE_RING@@_b:3000 {`. The example is now a template rendered by `scripts/render-ring-caddy.sh` | `docs/deployment/forqsite.caddy.example:1-8,50`; commit `7345664855b882ea8a99122019412fdc9aaa95d7` |
| GAP-005 port | Keep it as written. Refresh line numbers | `docs/first-run.md:170,272-291,332-335`; `package.json:47` |
| GAP-007 media backup | Keep it. Say that the dump is custom-format now | `scripts/backup.sh:72-75` |
| GAP-008 key name | Keep it as written | `scripts/restore.sh:5-8,38-42`; `docs/configuration.md:527` |
| GAP-009 `set -x` | **Close.** Move its claim to `closed[]` with `closed_by` `139a8ba716880bfb78fc8d64433f6bc697577b43`, path `scripts/backup.sh`, and remove the gap from both pages | `backup.sh:37,66` has only `set +x` |
| GAP-010 doc drift | Keep it. Refresh the evidence | `first-run.md:26` vs `operator-runbook.md:39`; `configuration.md` lacks `DEFAULT_ORG_FEATURES`, `TRUSTED_PUBLISHERS` and `REQUIRE_PACK_SIGNATURES` (read at `config.ts:317,360,361`); `firstrun.sh:279` |
| GAP-012 field-key rename | **Rewrite** (details below) | |
| GAP-013 unanchored grep | **Rewrite**: the grep now matches **9** lines of `.env.local.example`, not 4, including the `TEST_DATABASE_URL` lines | runbook `:1441,1462`; `.env.local.example:6,9,13,33,43,68,70,74,81` |
| GAP-014 password in argv | **Close.** `closed_by` `54a683fd3be3b5ad210379330ffb5835cd6def3d`, path `scripts/backup.sh` | `backup.sh:13-16,33-55`; `restore.sh:53-75` |
| GAP-015 `file:` install page | Keep it as written | `src/app/platform-admin/block-providers/install/page.tsx:57` |

**GAP-012 rewrite.** The decision on renamed keys is still unmade
(forqsite `docs/phase-do-later.md:4145`), so the gap stays open. Two things changed:
- **It is now reported.** EDIT-033 opens a stored block with the fault shown and offers a
  repair. The read-only content doctor at `/platform-admin/content-doctor` reports an
  `UNUSED_KEYS` class (runbook `:3570-3601`). That meets the gap's done-when 4. Say that part is
  done, and keep the gap open for the migration decision.
- **The loss happens later.** A block left untouched is kept unparsed
  (`src/services/block-registry/index.ts:697-701`). Only a block the author edits is re-parsed,
  and its dropped keys are reported (`:747-752`). So the old value is lost on the next edit of
  that block, not on the next save of the page.

Refresh the stale line references: `index.ts:558`, `core/index.ts:166`, and `BlockEditor.tsx`
around `:2967`.

**New gaps.** Add each one in the gap-handoff format (problem, evidence, how to fix, done when),
with an `added` claim, a new `C-` id and an `ADDED:` note.
1. **Dumps written before forqsite's custom-format change cannot be restored through
   `restore.sh`** (P2 data-safety). `restore.sh:77-82` refuses them, and forqsite documents only
   the refusal (runbook `:1469-1471`). Done when forqsite documents or ships a supported route
   for legacy `.sql.gz` dumps.
2. **Migration checks are manual on a single-instance install** (P2 correctness). Nothing runs
   `db:check-migration-hashes` at start (runbook `:140-145`). Only the Docker ring steps run it.
   Done when the default install path runs the check before serving, or the runbook's upgrade
   sequence makes it a required step.
3. **forqsite's docs contradict themselves on custom-domain DNS** (P3 doc drift). Runbook §6.2
   says partners get a CNAME to the managed hostname and never an edge IP. `configuration.md:790`
   still describes an apex A record for `CUSTOM_DOMAIN_DNS_TARGET`. Done when the two agree.

You may fold item 3 into GAP-010 instead, if that reads better. Say which you chose in the
hand-back.

**Also refresh:**
- the page's gap count, P-group totals and TL;DR, including dropping GAP-009 and GAP-014 from
  the "last" bullet;
- the Known-gaps claim's evidence union;
- the README's "N items, GAP-003 to GAP-0NN" line;
- the Dev→Prod pipeline steps on `index.html` that cite a gap: Stage 03/04 ambers must still
  name open gaps, and a step whose gap closed turns green or is reworded.

## Requires

- CONTENT-045 is merged.

## Ensures

1. GAP-009 and GAP-014 appear on neither page. Each has a `closed[]` record whose `closed_by`
   commit is an ancestor of `cp-PM124-main` and not of `afed86a7`.
2. `stale-claims.py --no-commits cp-PM124-main` reports 0 `stale` and 0 `reopened`. The one
   exception is a claim CONTENT-047 owns, and the hand-back must name any such claim.
3. Every count on both pages and in the README matches the gaps listed.
4. Both bundles verify, and the selftests pass.

## Instructions

These are as in CONTENT-044.

## Tests

The same block as CONTENT-044, plus a headless render of `gap-handoff.html` and the index Known
gaps and pipeline routes.

## Out of scope

- Fixing any gap in forqsite.
- Releasing.
