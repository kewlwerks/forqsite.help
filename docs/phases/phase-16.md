---
era: "001"
phase_class: production
---

# forqsite.help — Phase 16: Catch up with forqsite at cp-PM124-main, now that forqsite.com sends readers here

← [Phase 15: Keep the published docs correct: fix reader-facing errors, then release against current forqsite](phase-15.md)

<!-- Phase doc = planning surface only. Story-level detail (acceptance criteria,
     file paths, implementation guidance, test instructions, codebase recon)
     belongs in docs/stories/<RAIL>/<ID>.md — not here. -->
## Goal

forqsite.com now links to this site as its public documentation, so readers arrive here
first. The site is pinned to forqsite `afed86a7` (`cp-PM107-main`, 2026-10-05). The newest
checkpoint is `cp-PM124-main` (2026-11-18), 1,168 commits later. Bring every page back in
line with that checkpoint:
- correct every claim that went stale or was already wrong;
- add the new operator-facing features;
- release the result through `release.sh`.

## State at the start (measured 2026-11-19)

`stale-claims.py --no-commits cp-PM124-main` reports:
`42 claims: 5 untouched, 28 holds, 9 stale, 0 unverified; 2 closed records: 1 closed, 1 reopened`.
- **Stale:** C-001, C-002, C-004, C-007, C-015, C-027, C-035, C-038 and C-042.
- **Reopened:** C-024 (GAP-004). Only its evidence symbol moved: the Caddy example became a
  rendered template. The gap itself stays closed.

Three read-only sweeps of forqsite at the tag found these further errors on the pages. None of
them are manifest claims, so the checker cannot see them:
- **Backup and restore.**
  - Backups are now custom-format `.dump` files read by `pg_restore`.
  - The cron prune matches `*.sql.gz`, so it silently never deletes anything.
  - The restore block's example file is refused.
- **prestart.** It never ran, because pnpm does not run pre/post scripts, and forqsite has now
  removed it. Four passages tell readers that `pnpm start` checks migrations.
- **Config.** The `TRUST_PROXY_CLIENT_IP` default is `false`, not `true`. This was already
  wrong at the pin.
- **Custom domains.** Domains are now verified by a TXT token and served with on-demand TLS.
  The page still describes an IP check.
- **Health.** The endpoint now consults the provider registry and has a `degraded` state.
- **SDK.**
  - The SDK is 5.1.0.
  - The delivery kit carries 4 tarballs and two more documents.
  - A block-type collision only warns.
  - Several per-pack rejections are described as fatal.
  - A rejected block no longer fails the whole save.
- **Gaps.** GAP-009 and GAP-014 are closed by forqsite. GAP-012 and GAP-013 need rewriting.
- **Repository.** forqsite's canonical repository is now `kewlwerks/forqsite`. The stamps,
  the clone URL and `release.repo` still name `nullvalues/forqsite`. The SDK keeps its
  `@nullvalues/` npm scope, and that is correct.

Each story spec carries the findings for its own area, with forqsite `file:line` references
at the tag.

## Scope decision (operator, 2026-11-19)

- **Correct everything and add all the new operator-facing content.**
  - The new content: on-demand TLS and token domain verification, the public media host,
    health states, the editor-contract review step and the Known deviations list.
  - Also: content import, the form inbox and per-site recipients, the content doctor, Google
    tag, homepage designation and embed providers.
- **Rename the repository slug to `kewlwerks/forqsite`** in the stamps, the manifest, the
  clone URL, `README.md` and `docs/brief.md`. Prove with a dry run that `restamp.py` accepts
  it before releasing.
- **Keep the existing ruling** that the site documents forqsite's default single-instance,
  non-Docker install. forqsite's own docs still call that the default
  (`docs/architecture.md:154-159`). The Docker "ring" path grew a great deal, but it stays a
  pointer to forqsite's runbook §12.2–12.6, not a route on this site.
- **Process:** content stories get one spec, a build and a review, with no proving passes
  (memory: keep a docs site simple). The release runs through the existing `release.sh`.
- **Public-reader hygiene still applies.** The site names the class of a mechanism, never this
  operator's deployment of it. forqsite's runbook §16.3 names internal addresses, an edge IP
  and an infrastructure repository. None of them may be carried onto the site.

## Stories

| ID | Title | Status |
|----|-------|--------|
| CONTENT-044 | Self-hoster routes: backup/restore for `.dump`, remove prestart claims, config and health corrections, clone URL and repository slug | complete |
| CONTENT-045 | Provider lifecycle and SDK: 5.1.0, kit contents, loader and save behaviour, stale claims C-007, C-015 and C-042 | complete |
| CONTENT-046 | Known gaps: close GAP-009 and GAP-014, rewrite GAP-012 and GAP-013, re-pin GAP-004, and add the gaps the sweep found | complete |
| CONTENT-047 | New operator-facing content: domains and TLS, media host, health states, editor contract, Known deviations, import, form inbox, content doctor, site settings, embed providers | complete |
| CONTENT-049 | Fix CONTENT-047 review findings: valid Caddyfile, TXT caching note, GAP-012 link, C-005 evidence | complete |
| CONTENT-048 | Release against cp-PM124-main (or the newest checkpoint at run time) | complete |

## Story ordering

CONTENT-044 → 045 → 046 → 047 → 049 → 048 (CONTENT-049 was added 2026-11-19 from the CONTENT-047 review and runs before the release), strictly in that order. Every story edits the same two
bundles and the manifest, so they cannot run in parallel. Each content story leaves
`stale-claims.py` free of `stale` findings and `reopened` records in its own area. CONTENT-048
starts only from a checker run with 0 stale and 0 reopened.

## What happened (2026-11-19)

- **Research.** Three read-only sweeps of forqsite at `cp-PM124-main` found the 9 stale
  claims and the reopened GAP-004 record that the checker reported. They also found about 15
  page errors the checker could not see, and the move of the repository to `kewlwerks/forqsite`.
  The operator chose "fix everything and add all new content" and the slug rename. CER-047 and
  CER-071 were pulled forward.
- **CONTENT-044 to CONTENT-047** each passed review on the first attempt.
  - Review LOWs and one MEDIUM were carried forward into CONTENT-047's spec. The MEDIUM was
    the C-005 save-path scope: only page-editor saves hold a refused block. Template actions
    refuse the whole action, and single-block saves and imports reject.
  - CONTENT-047's spec said the template actions hold. Source showed they refuse, and the page
    follows source.
- **CONTENT-049 was added from the CONTENT-047 review.** The orchestrator ran
  `caddy validate`, using the local caddy image with no network, on the Step 4 Caddyfile. It
  failed on a one-line `tls { dns … }` block that predates this phase. The story split that
  block, removed a deployment-specific DNS caching figure, linked GAP-012 to the content doctor,
  and added `pages.ts` evidence to C-005. It passed review.
- **Tracker.** The CONTENT-049 reviewer's verdict was not parsed (the hook logged
  `skip:no-outcome`). Its effort row was reconciled by hand, with a note on the row.
- **Release.** The dry run passed with 31 open, 8 changed, 27 added and 0 unverified. The
  restamp's per-claim results are measured against the previous release's pages. The
  operator then ran `release.sh --yes cp-PM124-main`, which moved the pin from `afed86a7` to
  `80ee3f95`.
  - The release commit's subject counts checker verdicts from the new pin instead: 67 claims,
    6 untouched, 61 holding. That is a different measurement of the same manifest.
  - It made release commit `b5ff459` and the annotated tag `rel-80ee3f95`.
  - The release was deployed, drift-checked and pushed.
  - Both bundles serve the bytes committed at the tag.
  - The provenance sidecar names `b5ff459`.
  - Every stamp reads `kewlwerks/forqsite@80ee3f95`.
- **Gaps.** The list holds 10 gaps:
  - closed: GAP-009 and GAP-014;
  - added: GAP-016 and GAP-017;
  - GAP-010 absorbs forqsite's custom-domain DNS contradiction.

## Backlog promotions (operator, 2026-11-19: both pulled into CONTENT-044)

- **CER-047** (a non-superuser restore stopping at `COMMENT ON EXTENSION vector`). forqsite now
  restores as the database owner with `pg_restore --no-comments` (`scripts/restore.sh:20-33,97`).
  CONTENT-044 resolved it by stating the owner requirement, and the CER is closed.
- **CER-071** (other libpq variables reaching the restore). `restore.sh` now moves a URL
  password into `PGPASSWORD` itself, but `PGHOST`, `PGSSLMODE` and the others still pass
  through. CONTENT-044 widened the `unset` line, and the CER is closed.

## Schema delivery

| Object | Management surface | Exception |
|---|---|---|
| none | — | This phase adds no persistent object. |
