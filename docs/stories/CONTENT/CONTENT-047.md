---
id: CONTENT-047
rail: CONTENT
title: "New operator-facing content: domains and TLS, media host, health states, editor contract, Known deviations, import, form inbox, content doctor, site settings, embed providers"
status: complete
phase: "16"
story_class: content
auth_gated: false
schema_introduces: false
primary_files:
  - index.html
touches:
  - index.html
  - docs/claims-manifest.json
narrative_roles: []
---

## Context

forqsite.com now sends its readers here, and since the pin forqsite has shipped
operator-facing features that the site does not cover. Each item below is new or expanded
content on `index.html`. Write it for a self-hoster on the default single-instance install, in
the site's existing voice and route structure. Pick the route each item belongs in; the
suggestions in brackets are only a guide. Keep each section as short as its subject allows: a
paragraph, a command block where the reader runs something, and a link-out to the forqsite
runbook section for the full detail.

All references are to forqsite at `cp-PM124-main`.

1. **Custom domains: token verification and on-demand TLS** [Prod install Step 4, plus
   request flow].
   - Verification:
     - The customer adds a TXT record `_forqsite-verify.<domain>` carrying the token, plus a
       CNAME (ALIAS at an apex) to the managed hostname.
     - The button is **Check DNS**. It queries 1.1.1.1, 8.8.8.8 and 9.9.9.9 only, needs
       outbound UDP and TCP on port 53, and is rate-limited to once per 30s.
     - It does not check the address. No partner is ever given an edge IP.
   - TLS:
     - Certificates are issued on demand, gated by `GET /api/internal/tls-ask?domain=`, which
       is served only for Host `127.0.0.1`.
     - The non-Docker Caddyfile on the page gains the global
       `on_demand_tls { ask http://127.0.0.1:<port>/api/internal/tls-ask }` option and the
       catch-all `https://` site block. Use the page's own port, consistent with GAP-005's
       framing.
   - Evidence: runbook §6.2–6.3 (around `:751-800`), `src/app/api/internal/tls-ask/route.ts`.
   - Also replace the old "Verify DNS / resolves to the correct IP" text.
2. **Public media host and signed links** [Production topology plus config].
   - `MINIO_PUBLIC_URL` is the public media host. Links are presigned for it, and the edge
     must proxy it to the store with Host unchanged.
   - Boot refuses when `APP_URL` is https and the media scheme is http.
   - `PAGE_LINK_TTL_SECONDS` (24h) and `BATCH_DOWNLOAD_TTL_SECONDS` (300s).
   - Pages that carry links render `no-store`.
   - Add a Caddy media-host block to the page's Caddyfile.
   - Evidence: `configuration.md:282,317-321`; runbook §6.4.
3. **Health states** [Incidents, plus uptime monitoring]. The four `/api/health` outcomes
   (CONTENT-044 lists them), and what an uptime monitor should alert on. `degraded` means a
   pack was rejected and the site still serves. A 503 `providers` means no pack loaded.
   Evidence: `src/app/api/health/route.ts`; runbook `:2803-2813`.
4. **The editor-contract review step** [Provider lifecycle, at the swap's step 1].
   - Before install, run `pnpm pack:editor-contract <unpacked pkg>`; it is checklist item 9.
     It runs the pack's code, so run it where that is acceptable. Exit codes 1 and 2.
   - A block type no author can complete stays loaded, is offered disabled in the pickers, and
     is listed under "Editor contract" on Block Providers.
   - Evidence: runbook §14.1 (`:2738-2760`), §14.4; spec:555.
5. **Known deviations** [Where a pack comes from]. `known-deviations.md` ships in the kit and is
   forqsite's one list of where the platform differs from its spec. It currently holds KD-01,
   KD-02, KD-10 and KD-16. Tell the reviewing operator to read it alongside the checklist.
6. **Content import** [Day-two runbook]. `pnpm import:content`, and Platform Admin →
   Organisations → [org] → Imports. Always dry-run first. Exit codes 0, 10, 1 and 2, with their
   meanings from runbook §15.
7. **Form inbox and per-site recipients** [Day-two, plus scheduler note].
   - Page-form posts reach the tenant Inbox (`/api/page-forms`).
   - Each site sets up to 5 notice recipients (`settings/form-email`), who are emailed directly,
     not through `notifications-drain`.
   - Limits: 64 KiB per post, 30 fields, 5 posts per visitor per tenant per hour, 20 emails per
     site per hour.
   - Pack authors opt in with `inboxKey` and `<form method="POST" data-inbox-key>`.
   - Correct the scheduler and incident text that says form alerts go only to
     `ADMIN_NOTIFY_EMAIL`.
   - Evidence: `src/lib/form-notice.ts`; spec:488-500, 659-665; migrations 0100 and 0101.
8. **Content doctor** [Incidents]. `/platform-admin/content-doctor` is read-only. It lists invalid
   stored block rows per organisation, including the `UNUSED_KEYS` class. Link it from GAP-012.
   Evidence: runbook `:3570-3601`.
9. **Site settings** [Day-two, one short list]: Google tag IDs (`settings/google-tag`) and
   homepage designation (`settings/homepage`).
10. **Embed providers allow-list** [Config, plus backup asset 4]. `EMBED_PROVIDERS_PATH` defaults
    to `config/embed-providers.json`. A malformed list stops boot (`src/instrumentation.ts:22-24`).
    Back it up with `config/providers.json`. Core gains `embed_block`. Evidence:
    `configuration.md:546-554`.

**Carried from CONTENT-044 review (two LOWs, 2026-11-19):**
- Restore block: after the widened `unset` line, add that the password must then come from
  `DATABASE_URL` in `.env.local` or from `~/.pgpass` (`PGPASSFILE` is not unset). An exported
  `PGPASSWORD` with a password-less URL no longer authenticates.
- The `scripts/ring-db.sh wipe` sentence: show it with the same `pnpm exec dotenv -e .env.local --`
  wrapper the restore uses, and state that it refuses a superuser and refuses while other
  sessions are connected.
- Make the `MINIO_PUBLIC_URL` config row's pointer name the section this story actually adds,
  and add the row's conditional requirement (when `APP_URL` is https and `MINIO_USE_SSL` is
  not true).

**Carried from CONTENT-045 review (one MEDIUM, two LOWs, 2026-11-19):**
- MEDIUM. In the Provider packs (condensed) "Block configuration." paragraph and in claim C-005,
  "On every save" overstates the hold-at-stored behaviour. Only the page-editor saves hold a
  refused block at its stored state: `savePageBlocksAction`, `saveOrgPageBlocksAction`, and the
  template create/promote actions, all of which pass a `stored` context. The no-`stored` path
  (`validateBlockDataAgainstRegistry` in `block-registry/index.ts`) still rejects the whole save
  with `invalid_data`. That path is reached by `saveBlockAction`, by bundle and content-bundle
  import, and by a block with no `storedIndex`. Say which saves do which. Re-quote C-005
  (`changed`) with evidence for both paths.
- LOW. Boot steps: move "a manifest with no core entry is fatal" out of step 07's per-pack text.
  The check runs after the per-pack loop (loader:625) and is fatal to the whole load.
- LOW. The media bullet: make it explicit that the same-organisation resolution applies to
  render-time resolution, while the handle's `media.getUrl` stays current-tenant-scoped.

Add a manifest claim for each new factual statement that a forqsite change could later
falsify, and at least one per numbered item:
- result `added`, a new `C-` id, an `ADDED:` note;
- evidence as `{path, symbol}` literals that `git grep -F` finds at the tag.

Cover these only by name in the existing opt-in Docker sentence, not as routes:
- the ring scripts;
- the ring-settings keys (`STORE_*`, `EDGE_*`, `FORQSITE_CADDY_*`, `ROUTE53_*`);
- `object-store-probe.ts`.

## Requires

- CONTENT-046 is merged.

## Ensures

1. All ten items render on the routes chosen, and every new command block's copy button copies
   the literal shown.
2. No section names a host, an IP, an internal path or this operator's deployment. Generic
   placeholders only.
3. Every new claim holds at `cp-PM124-main`. `stale-claims.py` reports 0 stale and 0 reopened
   across the whole manifest.
4. Both bundles verify, scripts pass `node --check`, and the selftests pass. The sidebar and hash
   routing reach every new or renamed anchor in a headless render.

## Instructions

These are as in CONTENT-044. Where forqsite's own docs disagree, follow the runbook and say so,
or file it as a gap through CONTENT-046's mechanism if that story did not.

## Tests

The same block as CONTENT-044, plus a headless render of every route this story touched.

## Out of scope

- A Docker or ring route.
- Releasing.
