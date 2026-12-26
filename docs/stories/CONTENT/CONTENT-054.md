---
id: CONTENT-054
rail: CONTENT
title: "Install and backup steps that are safe to follow as written"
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
narrative_roles: []
---

## Context

An adversarial review on 2026-12-25 found that a self-hoster who follows the install pages
exactly can end up with an instance that is easy to take over or to block. Every point below was
checked against forqsite at `cp-PM161-main`. This repository is public. The page text states
what to do, and why in one clause. It never describes how a control can be bypassed, and the
manifest evidence for new claims cites code and docs, not mechanisms.

## Instructions

1. **The dev admin account.** The Dev environment step that says `db:bootstrap` and
   `db:seed-platform` "both create the first platform admin" is replaced. The new text says:
   - `db:bootstrap` creates a dev account with a published password, and must never be run on an
     instance anyone else can reach. Use `db:seed-platform` with your own exported values.
   - `firstrun.sh`'s printed next steps still name `db:bootstrap`. The GAP-010 cross-reference
     stays.
   - If it was ever run on a reachable instance, delete that account.

   Production install gets the same one-line warning.
2. **Firewall.** Production install gets an inbound firewall step, before the app is started. It
   says:
   - the start script listens on every interface;
   - only the reverse proxy should reach the app port(s), and Postgres and MinIO stay private;
   - allow only ssh, 80 and 443 from outside;
   - the app relies on the proxy to tell it who the client is.

   The Zero-downtime section's second port is covered by the same rule.
3. **Client address behind a proxy.** The READ FIRST box stops presenting
   `TRUST_PROXY_CLIENT_IP` as optional tuning. Behind a proxy, set both keys. Left at the default,
   the per-visitor form limit (5 posts an hour) applies to the whole site, and some per-address
   limits are off. The Operations sentence "Each visitor gets 5 posts per hour per site" gains the
   same condition.
4. **Before go-live checklist.** Add a short checklist at the end of Production install:
   - the firewall (step 2);
   - remove the `PLATFORM_ADMIN_*` lines from `.env.local` once the admin is created;
   - set both proxy keys (step 3);
   - set the form check key;
   - turn on `CSP_ENFORCED` once the report-only period shows no breakage;
   - set `REQUIRE_PACK_SIGNATURES` where your packs are signed;
   - log in as the new admin and enrol TOTP straight away.

   Each item links to the section that explains it. Verify each variable name and default at the
   tag.
5. **CER-072.** The media backup block's `mc alias set` stops putting the secret key on the
   command line: leave the keys off so `mc` prompts, as the CER's fix shape says.
6. **CER-073.** The backup text says to keep `BACKUP_DEST_DIR` owner-only, because the dumps hold
   every user row and the encrypted AI credentials. Do not reintroduce a mode for `.env.local`:
   that was rejected in CER-069.
7. **CER-074.** The Step 4 Caddyfile gets the `respond /api/internal/* 404` matcher in every site
   block, not only the `https://` catch-all.

Edit through `scripts/bundle-template.py`. Every claim whose quoted text changes gets a `changed`
result and note. New statements get `added` claims, with evidence symbols that exist at
`cp-PM161-main`.

## Ensures

1. No page text says or implies that `db:bootstrap` is a safe way to create a production admin.
2. Production install has the firewall step before the first `pnpm start`, and ends with the
   go-live checklist.
3. The 5-posts limit is stated with its condition, everywhere it appears.
4. CER-072, CER-073 and CER-074 are fixed as described, and each is marked
   `RESOLVED Phase 18 — CONTENT-054` in `docs/cer/backlog.md`.
5. No page text or manifest entry describes forging a header, skipping a check, or any other way
   past a control.
6. `stale-claims.py --no-commits cp-PM161-main` reports 0 stale and 0 reopened. All selftests pass,
   and `bundle-template.py verify` passes on `index.html`.

## Out of scope

- Fixes in forqsite itself (handed to the operator privately).
- The spam filter and pack install wording (CONTENT-055).
