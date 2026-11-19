---
id: CONTENT-045
rail: CONTENT
title: "Provider lifecycle and SDK: 5.1.0, kit contents, loader and save behaviour, stale claims C-007, C-015 and C-042"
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
  - docs/claims-manifest.json
narrative_roles: []
---

## Context

All references are to forqsite at `cp-PM124-main`. Short names used below:
- spec = `docs/block-provider-spec.md`
- contract = `docs/handoff/forqsite-sdk-handover-contract.md`
- loader = `src/services/block-registry/loader.ts`
- runbook = `docs/operator-runbook.md`

### Stale claims

- **C-007 (`aaac.generate` attribution).** The defect is still there.
  `src/services/adaptive/triggers.ts:223` builds the generate handle with `providerId: 'core'`.
  forqsite moved the disclosure out of the spec into `docs/handoff/known-deviations.md:49-60`,
  as entry KD-16. KD-16 adds two points:
  - the namespace is shared with every other pack's generate hook;
  - the workaround is to prefix storage keys and log messages with your provider id.

  Endpoint handlers carry the pack's own id (`src/app/api/providers/[providerId]/[...rest]/route.ts:104`).
  Rewrite the page text to say all of this. Re-point the evidence to the KD-16 heading and the
  `triggers.ts` line.
- **C-015 (a missing client component's only signal is a log line).** This is now false.
  - The admin page calls `getLastLoadRejectionsAll()`
    (`src/app/platform-admin/block-providers/page.tsx:42`, `case 'client-registry'` at :55-59).
  - `/api/health` reports rejected packs as `degraded` with `rejectedPacks:[{id,cause}]`.
  - The log line remains (loader:593).
  - Correct two sentences in the same paragraph: "never consults the provider registry", and
    "this class is not among them".
  - The causes are `namespace`, `predicate-not-issued`, `predicate-registry-unavailable` and
    `client-registry`. A missing module fails the whole load, and health then answers 503
    `subsystem:'providers'`.
  - New evidence symbol: `const rejections = getLastLoadRejectionsAll()`.
- **C-042 (`file:` install withdrawn).** The claim holds. Replace only the vanished evidence item
  with the contract symbol ``**`file:` is not an option here, and this is why it is named rather than merely omitted.**``
  (contract:395). Confirm it with `git grep -F`.

### Other assertions that are wrong

| Page says | At the tag | Evidence |
|---|---|---|
| SDK is 5.0.0; peer `^5.0.0` | **5.1.0**. The scaffold's peer is `^5.1.0`, and `^5.0.0` still resolves. 5.1.0 adds `BLOCK_CATEGORIES`/`BlockCategory`, and an optional `category` and `description` on block types (the picker groups by category). Minor, not breaking | `packages/forqsite-block-provider-sdk/package.json:2-3`; `src/block-provider-sdk/CHANGELOG.md:12-25`; spec:182-204 |
| Render context: tenant, organisation and page ids | Also an optional `slug` (public renderer only) and `tenantHandle` | spec:136-142 |
| Media failure example: "a key belonging to another tenant" | A key from another tenant **of the same organisation** now resolves. Failure means a key from another organisation, no storage configured, or an error | spec:156-160 |
| Boot step 06: "block-type collision = fatal" | The first registered wins. The later one is ignored with a warning. This was already wrong at the pin | `src/services/block-registry/index.ts:166-181`; spec:554 |
| Boot steps list | The per-pack checks are missing: predicate, namespace, client-registry, `predicate-registry-unavailable` (fail closed) | loader:553-621 |
| "Every validation failure above (except SDK version) is fatal at boot… stops the process" | A signature failure only warns unless enforced. The predicate, namespace and client-registry checks are per-pack. A fatal load does not stop the process: the cached promise resets, every caller retries, and health returns 503 | loader:378-381, 677-679 |
| Fatal list (the "What the loader rejects" paragraph) | Add: an invalid manifest id, a signature failure when enforced, no default or `provider` export, a cross-scope `clientComponent`, a missing `core` entry | loader:333-337, 384-391, 410-420, 503-533, 625 |
| "A block whose data does not parse rejects the whole save" | The refused block is held at its stored state, and the rest of the page saves. Validation and key-stripping apply only to blocks the author changed | spec:460-465, 483-485 |
| Kit: three tarballs, plus README and SHA512SUMS.txt | **Four tarballs:** SDK, scaffold, provider validator, and content validator `@nullvalues/validate-forqsite-content`. Plus `README.md`, `known-deviations.md`, `provider-delivery-contract.md` and `SHA512SUMS.txt`. Kit cuts are versioned (revision 3 is 2026-11-16: SDK 5.1.0, scaffold 0.3.0, provider validator 0.4.0, content validator 0.4.1) | contract:184-223, 534-560 |
| "Keys are never overwritten" | Tarball keys are never overwritten. The packument key is mutable by design: it is replaced on each release, and existing versions' `dist` is kept | runbook:3453-3466 |
| Publishing step 3 (upload by hand) | Uploads go through an operator-side publish script that has a dry run and refuses to overwrite an existing tarball key. The review-record template has a required `## Store packument` section. `scripts/pack-publish-check.sh` and a committed `packument.store.json` gate what the store lists (`--inbound` for a first version that arrived without a packument) | runbook:3133-3290, 3392-3450 |
| Handle members | Also `ctx`, plus `hints` (generate only) | spec:425-436 |
| `rolling-restart.sh` A then B | It now also reads `/api/health` before and after, and **warns but exits 0** on a newly rejected pack | `scripts/rolling-restart.sh:20-47` |
| Signature max age, 730 days | This is the default of `FORQSITE_MANIFEST_SIGNING_MAX_AGE_DAYS`. Name the key | `src/lib/config.ts:360-369` |
| Boot step 07 | `block_providers.version` now comes from the installed `package.json` | loader:637-671 |

Everything else in the section was confirmed true at the tag and stays as it is: the predicate
rules, sdkVersion warn-only, the seven-step swap, private seeding, generated registries, the pack
store being anonymous and read-only, `verify:provider-pins`, SHA512SUMS being unsigned, the
validator's not-evaluated list, the signature gate's defaults, and the restart banner.

The editor-contract review step and Known deviations get their own sections in CONTENT-047.
This story only links to them where the swap sequence's step 1 (review) names the checklist.

## Requires

- CONTENT-044 is merged.

## Ensures

1. Every row of the table above reads correctly on the rendered Provider lifecycle route.
2. C-007, C-015 and C-042 are not `stale` at `cp-PM124-main`. Any claim whose quote changed
   carries `changed` and a `CHANGED:` note.
3. The `peerDependencies` example shows `^5.1.0`, and "The current SDK is 5.1.0".
4. No sentence on the page tells the reader that a per-pack rejection or a collision stops boot.
5. Both bundles verify, the scripts pass `node --check`, and the selftests pass.

## Instructions

These are as in CONTENT-044:
- edit through the bundle tool;
- use the manifest serialisation that story names;
- write no deployment specifics (the runbook §16.3 caution);
- commit through `commit-story-worktree`.

## Tests

The same block as CONTENT-044, plus a headless render of the Provider lifecycle route.

## Out of scope

- The gap writeups.
- The new sections in CONTENT-047.
- Releasing.
