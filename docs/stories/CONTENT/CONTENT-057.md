---
id: CONTENT-057
rail: CONTENT
title: "Quote forqsite's source only where the quote reveals nothing an attacker can use"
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
  - docs/stories/CONTENT/CONTENT-002.md
narrative_roles: []
---

## Context

forqsite's source is private. This repository is public, and its claims manifest quotes about 210
lines of forqsite code as evidence (the rest of its 330 quotes are forqsite's own operator docs).
On 2026-12-28 the operator asked to remove any quote whose content is a security risk, judged by
what the line says, not by how many lines there are.

Nearly all of them are safe: script names, env-var names, constants and defaults that operators need
and that the page already states, error strings, migration names. Three groups are not. All
references are to forqsite at `cp-PM161-main`.

This repository is public. In the spec, the page, the manifest and commit messages, say what an
operator should do or expect. Never say how an endpoint decides whom it answers, or why a
removed quote was a risk.

## Instructions

1. **The dev admin password.**
   - Stop printing the dev admin password's value anywhere on index.html. There are two places: the
     Dev step that lists the `.env.local` dev defaults, and the "Dev defaults create …" note.
   - Say instead that the dev admin's email and password are the `PLATFORM_ADMIN_EMAIL` and
     `PLATFORM_ADMIN_PASSWORD` lines in `.env.local`, and keep the TOTP enrolment advice.
   - In the manifest, remove the evidence symbols that contain the password value: the
     `src/db/bootstrap.ts` `DEV_PASSWORD` line and the `.env.local.example` `PLATFORM_ADMIN_PASSWORD`
     line. Replace them with verbatim anchors that prove the same claim without the value, such
     as the bootstrap warning comment and the bare key `PLATFORM_ADMIN_PASSWORD=`.
2. **Internal endpoint access (tls-ask).**
   - Remove from index.html both sentences that say what the request must carry to be served
     (Architecture, and Production install's custom domains).
   - Keep what an operator needs: Caddy's `ask` points at the app on the loopback address, every
     Caddyfile site block (`https://` included) answers `/api/internal/*` with 404 itself, the
     status codes, and the 404 self-test curl.
   - In the manifest, change C-051's claim text the same way. Remove the two `src/middleware.ts`
     evidence symbols. Keep the route's status-code symbols and the Caddyfile example's
     `respond /api/internal/* 404`.
3. **Health detail.**
   - In the manifest, remove the two `src/app/api/health/route.ts` symbols that show how the
     endpoint decides who gets the pack list: the loopback host set, and the single-entry check.
   - Change C-072's claim text to what the page tells operators: read it on the app host for
     the pack ids and causes, and a read through the edge proxy gets only the count. Keep the
     `rejectedPackCount` symbol.
   - The page text can stay as it is.
4. **Leave the rest.** Do not touch the other quotes. Config defaults (CSP, pack signatures, the
   form check key), the human-check work bound, rate-limit constants and the doc-prose symbols stay.
   The page states them on purpose, or browsers already receive them.

Edit the pages through `scripts/bundle-template.py`. Every claim whose text, quote or evidence
changes gets a `changed` note that says what changed, not why it was a risk.

## Ensures

1. Neither page nor `docs/claims-manifest.json` contains the dev admin password value.
2. Neither page nor the manifest says what a request must carry for `/api/internal/tls-ask` or for
   the detailed health answer to be served. No manifest symbol comes from `src/middleware.ts`'s
   tls-ask gate or from the health route's loopback checks.
3. An operator can still set up the dev admin, Caddy's on-demand TLS with the 404 matcher in every
   block, and read the pack list on the app host, from the page alone.
4. No other evidence symbol is removed.
5. `FORQSITE_CLONE=/mnt/work/forqsite python3 scripts/stale-claims.py --no-commits cp-PM161-main`
   reports 0 stale, 0 unverified and 0 reopened. All selftests pass, and
   `bundle-template.py verify` passes on both bundles.
6. No tracked file prints the dev admin password value (added after review: `docs/stories/CONTENT/CONTENT-002.md` carried it).

## Out of scope

- Rewriting git history. Older manifest and page versions stay in the public history. That is
  the operator's call, and it is not part of this story.
- Changing forqsite itself (handed to the operator privately).

## Scope widenings

| path | reason | widened_at |
| --- | --- | --- |
| docs/stories/CONTENT/CONTENT-002.md | Review MEDIUM: an old story spec still printed the dev admin password value; the repo is public. | 2026-12-29T02:58:09Z |

