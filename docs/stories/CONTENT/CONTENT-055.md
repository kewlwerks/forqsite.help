---
id: CONTENT-055
rail: CONTENT
title: "Spam filter and pack install wording that neither overstates nor over-explains"
status: complete
phase: "18"
story_class: content
auth_gated: false
schema_introduces: false
primary_files:
  - index.html
  - docs/claims-manifest.json
touches:
  - index.html
  - docs/claims-manifest.json
  - gap-handoff.html
narrative_roles: []
---

## Context

The 2026-12-25 adversarial review found two places where the Operations and provider pages say
more than a self-hoster needs, or claim more than the code does. All references are to forqsite
at `cp-PM161-main`. This repository is public: say what operators should do and expect, not how
scoring can be avoided.

## Instructions

1. **Form spam filter.**
   - Remove the exact scoring rules from the public page: the default flag score, the two-signal
     minimum, and which check results flag on their own.
   - Say instead that posts are scored on several signals, that a flagged post goes to the Spam
     folder, and that the platform admin sees and tunes every weight and threshold at
     `/platform-admin/form-spam`.
   - Keep the retention, digest, Not spam and per-site override statements.
2. **Human check.** Say plainly that the check is one scoring signal, not a gate: a post that
   arrives without a solution is still taken and scored. (A sentence saying that setting the key
   makes bot posts likelier to be flagged was dropped after review: it overstates what the key does.)
   Keep the key, 503, start-up length rule and FormGuard
   statements.
3. **`file:` pack installs.** Both places that say "forqsite's pin check rejects it" say instead
   that the pin check rejects a `file:` pin when you run it, that nothing runs it for you, and
   that forqsite's own install page still shows the `file:` form (GAP-015). Do not install a pack
   from a tarball someone hands you.
4. **Fixes come from one place.** Add one line to both pages, near the known gaps: fixes land only
   in forqsite's repository and release notes, and this site never asks you to fetch a script or
   package from anywhere else.

Edit through `scripts/bundle-template.py`. C-073 and any other claim whose quote or claim text
changes gets `changed` with a note. A claim whose content is removed from the page is retired the
way earlier phases retired claims (see `docs/architecture.md`, claims manifest schema).

## Ensures

1. The page no longer states the flag score, the two-signal rule or which check results flag a
   post on their own.
2. The human check is described as a scoring signal, and nothing on the page suggests that setting
   the key stops bots.
3. Neither page says or implies that a `file:` install is rejected automatically.
4. The "fixes come from one place" line is on both pages.
5. `stale-claims.py --no-commits cp-PM161-main` reports 0 stale and 0 reopened. All selftests pass,
   and `bundle-template.py verify` passes on both bundles.

## Out of scope

- Changing forqsite's scoring or install page (handed to the operator privately).

## Scope widenings

| path | reason | widened_at |
| --- | --- | --- |
| gap-handoff.html | Ensures 4 puts the 'fixes come from one place' line on both pages; the spec omitted the gap page from touches. | 2026-12-26T03:11:01Z |

