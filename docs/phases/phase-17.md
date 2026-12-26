---
era: "001"
phase_class: production
---

# forqsite.help — Phase 17: Catch up with forqsite at cp-PM160-main

← [Phase 16: Catch up with forqsite at cp-PM124-main, now that forqsite.com sends readers here](phase-16.md)

<!-- Phase doc = planning surface only. Story-level detail (acceptance criteria,
     file paths, implementation guidance, test instructions, codebase recon)
     belongs in docs/stories/<RAIL>/<ID>.md — not here. -->
## Goal

The site is pinned to forqsite `80ee3f95` (`cp-PM124-main`, 2026-11-18). The newest completed
checkpoint is `cp-PM160-main` (`9d83c5e3`, 2026-12-21), 861 commits later. Bring every page back
in line with that checkpoint, add the operator-facing features that arrived in between, and
release the result through `release.sh`.

**Outcome (2026-12-25):** `cp-PM161-main` (`58f8d97c`) was tagged before the release, with a clean
check, so the phase released against it as `rel-58f8d97c` (CONTENT-053 and CONTENT-052).

forqsite's `main` is further on (PM161 is in progress). Work after the checkpoint is not
documented here.

## State at the start (measured 2026-12-24)

`stale-claims.py --no-commits cp-PM160-main` reported 8 stale claims and 0 reopened records:
C-001, C-002, C-005, C-007, C-012, C-047, C-050 and C-057. All ten gaps are still open.

A read of forqsite at the tag found these further errors, which the checker cannot see:
- the Dev setup clone URL still named the old repository (missed in Phase 16);
- `/api/health` names rejected packs only to a read made on the app host;
- the scheduler has thirteen jobs, not ten;
- a private pack can be enabled by its owner organisation and by licence holders;
- the SDK is 5.3.0, and the last kit cut is revision 4;
- the "AAAC not running" row checked `aaacHints`, where the hook is what matters.

## Scope decision

The operator asked for the site to be caught up and set no narrower scope. This phase follows
the Phase 16 rulings (2026-11-19) unchanged:
- correct everything, and add all the new operator-facing content;
- the site documents the default single-instance, non-Docker install, and the Docker path stays
  a pointer;
- public-reader hygiene: the class of a mechanism, never this operator's deployment of it.

## Stories

| ID | Title | Status |
|----|-------|--------|
| CONTENT-050 | Self-hoster routes: correct what changed by cp-PM160-main, and add spam filter, human check, AI models, fonts and site settings | complete |
| CONTENT-051 | Provider lifecycle, SDK and known gaps at cp-PM160-main | complete |
| CONTENT-053 | Forms export of Inbox and Spam posts, at cp-PM161-main | complete |
| CONTENT-052 | Release against cp-PM160-main (or the newest checkpoint at run time) | complete |

## Story ordering

CONTENT-050 → 051 → 053 → 052. The first two edit the same bundles and manifest, so they were built
together. CONTENT-053 was added on 2026-12-25, when `cp-PM161-main` had been tagged with a clean
check: it adds the one operator-facing change in PM161, and CONTENT-052 then releases against it. CONTENT-052 is the operator's, and starts only from a checker run with 0 stale and
0 reopened.

## What happened (2026-12-24)

- CONTENT-050 and CONTENT-051 were built in a cloud session without the pairmode tooling, so no
  effort rows or permission files exist for them. An independent review of the diff stood in for
  the build loop's reviewer. It found one MEDIUM (how the editor sends a save) and five LOWs, all
  fixed in the same session.
- The stamps were not changed. They read `kewlwerks/forqsite@80ee3f95` until CONTENT-052 restamps
  them, as in Phase 16.
- `deploy-selftest.sh` and `restamp-selftest.sh` each report one failed case in that session,
  because it runs as root and those cases need a file or directory the user cannot access. Both
  fail the same way on the commit before this phase.

## What happened (2026-12-25)

- `main` fast-forwarded to the cloud session's commits. All selftests pass on this host, which does
  not run as root.
- An independent review of CONTENT-050 and CONTENT-051 passed with no CRITICAL or HIGH finding. Its
  MEDIUM: the gap page's content doctor evidence moved at `cp-PM161-main`. CONTENT-053 re-pins it to
  `docs/operator-runbook.md:3843-3874`. The old range, `3810-3842`, ended one line past the end of the
  file at `cp-PM160-main`, so the new range ends at the file's last line. Its LOW, `backup.sh:72-74`
  leaving out the closing `fi`, needs no change.
- CONTENT-053 adds the Forms export and claim C-088. The orchestrator removed one sentence the builder
  added ("A flagged post can leave the platform only this way"), because a database backup also carries
  posts off the platform.
- CONTENT-052 released against `cp-PM161-main` (`58f8d97c`), the newest checkpoint, whose check was
  clean: 84 claims, 9 untouched, 75 holds, 0 stale, 0 reopened. Release commit `f13ed0d`, tag
  `rel-58f8d97c`. Both bundles were deployed and verified, the drift check reported the served bytes
  match the ref for both, and `main` and the tag were pushed.

## Backlog promotions

None.

## Schema delivery

| Object | Management surface | Exception |
|---|---|---|
| none | — | This phase adds no persistent object. |
