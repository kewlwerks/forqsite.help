---
id: CONTENT-044
rail: CONTENT
title: "Self-hoster routes: backup/restore for .dump, remove prestart claims, config and health corrections, clone URL and repository slug"
status: complete
phase: "16"
story_class: content
auth_gated: false
schema_introduces: false
primary_files:
  - index.html
  - docs/claims-manifest.json
touches:
  - index.html
  - gap-handoff.html
  - docs/claims-manifest.json
  - README.md
  - docs/brief.md
  - docs/architecture.md
  - docs/cer/backlog.md
narrative_roles: []
---

## Context

The target is forqsite `cp-PM124-main`. Every forqsite reference below is at that tag. Read it with
`git -C "$FORQSITE_CLONE" show cp-PM124-main:<path>`, never from the clone's working tree. Confirm
every literal yourself before you write it onto a page or into the manifest.

### Backup and restore (C-001 union, C-027, C-035, C-038)

- **`scripts/backup.sh`**
  - Takes no arguments, and requires `BACKUP_DEST_DIR` and `DATABASE_URL` (`:30-31`).
  - Writes one custom-format archive, `forqsite_<YYYYMMDD_HHMMSS>.dump` (`:58`), using
    `pg_dump --format=custom --file "$TMP_FILE" "${DATABASE_URL}"` (`:67`). The write goes to a
    hidden temporary file, which is renamed into place only when the dump succeeds (`:59-68`).
  - A password in the URL is percent-decoded into `PGPASSWORD`, and the URL passed on is
    rebuilt without it (`:33-55`). The header says "The password never appears on a command
    line" (`:13-16`).
  - Only `set +x` remains (`:37,66`). There is no `set -x`.
  - The optional `BACKUP_S3_TARGET` mirrors the dump directory (`:72-75`). There is still no
    media backup.
- **`scripts/restore.sh <backup-file.dump> <expected-database-name>`** (`:3,44-47`)
  - Its key gate still reads `AI_CREDENTIAL_ENCRYPTION_KEY` (`:38`).
  - It handles the password the same way backup.sh does (`:53-75`).
  - It refuses any file `pg_restore --list` cannot read, and names `.sql.gz` in the refusal
    (`:77-82`).
  - It checks the target's identity and prints `Target: db @ host:port` (`:85-94`).
  - It restores with `pg_restore --no-comments --exit-on-error --dbname "${DATABASE_URL}"`
    (`:97`), then prints row counts.
  - Its preconditions (`:20-33`):
    - an empty target, with `vector` already created by a superuser;
    - it runs as the **database owner**;
    - `pg_restore` at the same major version as `pg_dump` or newer.
- **Consequences on the page** (Backup & recovery route):
  - The manual block's comment `→ forqsite_YYYYMMDD_HHMMSS.sql.gz` is wrong.
  - The prose "backup.sh hands DATABASE_URL, password included, to pg_dump as an argument…see
    GAP-014" is false.
  - **The cron prune `-name 'forqsite_*.sql.gz'` never matches.** Dumps accumulate without
    limit, offsite as well. This is the most harmful error on the page.
  - In the restore block, the example file `forqsite_20260101_120000.sql.gz` is refused, and the
    usage comment says `.sql.gz`.
  - In the restore notes, "ON_ERROR_STOP=1" should become `pg_restore --exit-on-error`. The
    "drop and recreate before retrying" advice still holds.
  - The page should add:
    - the database-owner and client-version preconditions;
    - that dumps written before forqsite's change (`.sql.gz`) cannot be restored through the
      script. forqsite documents only the refusal (`docs/operator-runbook.md:1469-1471`), so
      say that and state no workaround as forqsite's.
  - Recovery-scenario rows that name `.sql.gz` or `psql` are corrected the same way.
- `scripts/ring-db.sh wipe <db>` (runbook `:1500-1513`) is a supported way to empty a database
  that is in use. Mention it in one sentence, next to the "drop and recreate" advice.

### prestart (C-004 and four page passages)

- forqsite removed `prestart` in SEC-097. It had never run: pnpm does not run pre/post scripts
  by default, and forqsite never enabled them (`docs/stories/SEC/SEC-097.md:38`,
  `docs/phases/phase-do-later.md:2126-2130`).
- The runbook now says "a direct `pnpm start` runs neither migration check" (`:140-145`).
- `pnpm db:check-migration-hashes` exits 1 on any unsuppressed finding and is meant to be run
  by hand after a migrate. `pnpm db:check-migrations` always exits 0 with a `[WARN]`
  (`scripts/check-migrations.ts:60-63`).
- Page passages to correct, located in the extracted template:
  - "+ migration check via prestart";
  - "a unit restart refuses to boot against an unmigrated database";
  - "start and prestart scripts";
  - "prestart runs two migration checks";
  - the `journalctl … grep check-migration` advice in Incidents.
- The upgrade sequence gains `pnpm db:check-migration-hashes`, run after `pnpm db:migrate`,
  because nothing checks migrations at start.

### Config, request flow and health

- **`TRUST_PROXY_CLIENT_IP` defaults to `false`** (`src/lib/config.ts:349-353`). The header key
  is required only when it is `true`, and is ignored otherwise (`:354-357`). Correct the config
  table and the prod install prose. "No fallback between x-forwarded-for and x-real-ip" stays.
- **`APP_URL`** must be `http(s)://host[:port]` with no path, and its host must be in
  `PLATFORM_HOSTNAMES`, or boot refuses (`docs/configuration.md:210`, `config.ts:235-243`).
- **`RESERVED_HOSTNAMES`** also covers `<name>.<root>` for each `PLATFORM_RESERVED_NAMES` entry
  and the media host (`config.ts:458-491`).
- **`MINIO_PUBLIC_URL`'s** new meaning, as the public media host, is CONTENT-047's. Here,
  correct only the config-table row so it no longer reads as a plain CDN base, and point to the
  new section.
- **MinIO.** The stack row may say "MinIO, or any S3-compatible server"
  (`configuration.md:291-292`).
- **`/api/health`** (`src/app/api/health/route.ts`) now has four outcomes:
  - 200 `{ok:true}`;
  - 200 `{ok:true,degraded:true,rejectedPacks:[{id,cause}]}`;
  - 503 `subsystem:'providers'`;
  - 503 `db` or `minio`.

  Correct the prod-install health text. Correct "never consults the provider registry" in
  Provider packs (condensed). The full treatment is in CONTENT-045 and CONTENT-047.
- **Migrations.** The C-002 count is now **102**; the new files are 0100 and 0101. There are
  still no down files.

### Repository slug (operator ruling, 2026-11-19)

- forqsite's README (`README.md:3`) and runbook §2.1 give `github.com/kewlwerks/forqsite`.
- Make these changes:
  - change the clone command(s) on the page;
  - set the manifest's `release.repo` to `kewlwerks/forqsite`;
  - rewrite every stamp occurrence `nullvalues/forqsite@<sha>`, on both pages and in every
    `stamps[].text` in the manifest, to `kewlwerks/forqsite@<sha>`, keeping the sha;
  - update the mentions in `README.md` and `docs/brief.md`.
- Leave `@nullvalues/forqsite-block-provider-sdk` alone: it is an npm package scope, not the
  repository.
- `scripts/restamp.py:730` reads the slug from `release.repo`. Prove the rename with
  `scripts/restamp.py`'s dry-run or refusal path against `cp-PM124-main`, in a throwaway copy
  of the repo. Record the result in the review. If restamp refuses because the previous
  release's pages (tag `rel-afed86a7`) carry the old slug, stop and report it. Do not change a
  script in this story.
- The bootstrap command in `restamp.py:147` is history. Leave it.

### Pulled-forward backlog (operator ruling 2026-11-19: both in scope)

- **CER-047.** The owner precondition above resolves it. Mark the CER
  resolved, citing this story.
- **CER-071.** Add `PGHOST PGPORT PGUSER PGDATABASE PGSSLMODE PGPASSWORD`
  to the restore block's `unset` line. Then the checkout's `.env.local` alone decides the
  target. Mark the CER resolved.

## Requires

- Phase 15 is complete, and the tag `rel-afed86a7` exists.
- `FORQSITE_CLONE` names a clone that contains `cp-PM124-main`. Pass it on the command line
  only.

## Ensures

1. No page text says `.sql.gz` except where it names legacy dumps, and no page text says
   `prestart`. The cron prune matches `forqsite_*.dump`.
2. Every corrected fact above reads correctly on the rendered page.
3. Every manifest claim in this story's area (C-001's backup evidence, C-002, C-004, C-027,
   C-035, C-038, and any claim whose quote this story rewrote) is re-pointed at a literal that
   `git grep -F` finds at `cp-PM124-main`. `stale-claims.py --no-commits cp-PM124-main` no
   longer lists any of them as `stale`. C-001 may stay stale only for evidence that later
   stories own.
4. Every stamp on both pages reads `kewlwerks/forqsite@afed86a7`, and so does every
   `stamps[].text`. `release.repo` is `kewlwerks/forqsite`. The restamp dry run's result is
   recorded.
5. Both bundles pass `bundle-template.py verify`. Every edited script passes `node --check`.
6. The selftests pass.
7. CER-047 and CER-071 are marked resolved in `docs/cer/backlog.md`, citing CONTENT-044.

## Instructions

- Edit only through `docs/architecture.md` § Editing procedure: `verify`, `extract`, edit,
  `inject`, `verify`.
- Write the manifest as `json.dumps(m, indent=2, ensure_ascii=False) + '\n'`.
- For a claim whose quote changes, set `result` to `changed` with a `CHANGED:` note giving the
  old and new wording. `restamp.py` re-derives it at release anyway.
- Never write a host, an internal address or a filesystem path from forqsite's runbook onto a
  page.
- Commit through `commit-story-worktree`. Builders do not commit by hand.

## Tests

```bash
python3 scripts/bundle-template.py verify index.html && python3 scripts/bundle-template.py verify gap-handoff.html
FORQSITE_CLONE=<clone> python3 scripts/stale-claims.py --no-commits cp-PM124-main   # this story's claims not stale
for t in scripts/*-selftest.sh; do bash "$t" || exit 1; done
```

Also render-check: run `extract` and strip `<script>` before grepping for `.sql.gz`, `prestart` and
`nullvalues/forqsite@`. Then do a headless render of the Backup & recovery and Prod install routes.

## Out of scope

- The SDK section (CONTENT-045).
- The gap writeups (CONTENT-046).
- New feature sections (CONTENT-047).
- Restamping and releasing (CONTENT-048).
