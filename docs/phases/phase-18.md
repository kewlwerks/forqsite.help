---
era: "001"
phase_class: production
---

# forqsite.help — Phase 18: Self-hoster safety wording from the adversarial review

← [Phase 17: Catch up with forqsite at cp-PM160-main](phase-17.md)

<!-- Phase doc = planning surface only. Story-level detail (acceptance criteria,
     file paths, implementation guidance, test instructions, codebase recon)
     belongs in docs/stories/<RAIL>/<ID>.md — not here. -->
## Goal

<!-- State this phase's single purpose in one or two sentences (docs/architecture.md
     § Phase-authoring convention, INFRA-243). If the work naturally splits into more
     than one purpose, that's a signal to open a sibling phase, not to widen this one. -->
Make the install and operations pages safe to follow as written, without publishing how to get past any control.

## Origin

On 2026-12-25 the operator asked for an adversarial pair review (Fable and Opus, independent) of
whether publishing the site's incomplete work exposes anyone to attack or manipulation. Both
reviewers found the gap tracker net-positive: every gap is operational, and each one helps
self-hosters more than attackers. The exposures they found were in the main docs. The install
can be followed into an instance that is easy to take over or block, and two sections claim more,
or explain more, than they should. The operator approved a docs-only fix phase.

This repository is public. Specs, page text and manifest evidence in this phase describe what
an operator should do, never how a control can be bypassed. Findings that need a change in
forqsite itself went to the operator privately, not to `docs/cer/backlog.md`.

## Stories

| ID | Title | Status |
|----|-------|--------|
| CONTENT-054 | Install and backup steps that are safe to follow as written | complete |
| CONTENT-055 | Spam filter and pack install wording that neither overstates nor over-explains | complete |
| CONTENT-056 | Release Phase 18 against cp-PM161-main (or the newest clean checkpoint) | complete |
| CONTENT-057 | Quote forqsite's source only where the quote reveals nothing an attacker can use | complete |
| CONTENT-058 | Deploy CONTENT-057 against cp-PM161-main | complete |

## Story ordering

CONTENT-054 → 055 → 056. 054 and 055 edit the same bundle and manifest, so they are built in
sequence, not in parallel. CONTENT-056 is the orchestrator's release.

CONTENT-057 → 058 were added on 2026-12-28. The operator asked to remove any quote of forqsite's
private source from the public manifest whose content is a security risk. The same rule applies to
the page. 058 deploys 057 the way 056 deployed 054 and 055.

## Backlog promotions

CER-072 (MinIO secret key on the command line), CER-073 (owner-only backup directory) and CER-074
(`/api/internal/*` matcher in every Caddyfile block) are pulled into CONTENT-054, approved by the
operator on 2026-12-25. The review's remaining LOW findings that are safe to publish went to
Do Later as CER-075 to CER-078.

## What happened (2026-12-25)

- CONTENT-054's first review failed on one MEDIUM: claim C-091 in the public manifest named which
  per-address limits are off by default. The builder fixed it in the same worktree, with two LOW
  Step 2A clauses: a non-default ssh port, and the Docker path. The same reviewer then passed it.
- CONTENT-055 passed review with one MEDIUM. The spec had the page say that setting the form check
  key makes bot posts likelier to be flagged, which overstates it. The orchestrator removed the
  sentence from the page, C-075 and the spec.
- CONTENT-056: `release.sh` could not publish against the already-released `cp-PM161-main`
  (CER-079). The release job's last steps were run directly: deploy and drift-check at `37b1e2b`,
  then push. The story's Evidence section has the detail.

## What happened (2026-12-28)

- The operator asked to remove any quote of forqsite's private source whose content is a risk.
  Of the manifest's ~210 code quotes, six were removed in three groups (CONTENT-057). The page and
  the claim text were changed to match. The rest were judged safe and kept.
- CONTENT-057 passed review with one MEDIUM: an older story spec still carried a value the story
  removes. The orchestrator widened scope to that file and fixed it before merge.
- CONTENT-058 deployed and drift-checked at `dccbc82`, the same way CONTENT-056 did (CER-079).
  Earlier versions remain in the public git history; rewriting it was left to the operator.

## Schema delivery

For each new persistent schema object (table, collection, migration) introduced in
this phase, record the management surface before the phase is checkpointed.

| Object | Management surface | Exception |
|---|---|---|
| none | — | This phase adds no persistent object. |

---

### CP-18 Cold-eyes checklist

- [ ] written-never-read — does anything this phase persists have no reader?
- [ ] required-never-written — does any read path depend on a value no writer produces?
- [ ] duplicate state — is any fact now stored twice with independent writers?
- [ ] half-implementation — is any branch unreachable, or any producer without its consumer?

— developer fills in after phase completion —
