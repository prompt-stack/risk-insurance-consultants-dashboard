# Risk And Insurance Dashboard Repository Relocation

## Phase 0: Baseline And Manual Lookup

- Scope: relocate the clean Risk & Insurance Consultants dashboard into its client-application container.
- Instructions and references: global RUDI instructions, `business/AGENTS.md`, `system/AGENTS.md`, this repo's `README.md`, business ignore/manifest files, and the system registry.
- SWE guidance: explicit invariants, public-client visibility caution, post-change verification, and no unapproved deployment.
- Baseline: clean and synced `main` at `8ef5625a136a0ad171081ae52ab938e94e72a843`; origin uses the credential-free legacy `prompt-stack/risk-insurance-consultants-dashboard` URL recorded by the registry.
- Source: `/Users/hoff/dev/RUDI/business/engagements/risk-and-insurance-consulting/apps/risk-insurance-dashboard`.
- Target: `/Users/hoff/dev/RUDI/apps/clients/risk-and-insurance-consulting/dashboard`.
- Identity: directory inode `285907407`, `.git` inode `285957672`, device `16777234`, 52 files, 0 symlinks, 507,904 bytes before this checklist.
- No process, parent-tracked file, absolute-path consumer, or target collision exists.
- Invariants: preserve repository identity, Git state, public visibility policy, survey data, remote, and unrelated work.
- Exit criteria: baseline is reproducible and target is absent.

## Phase 1: Scope Lock

- In scope: same-filesystem rename, business pointer, exact ignore guard, manifest removal, registry update, local targeted commits.
- Non-goals: dashboard/data edits, remote changes, visibility changes, pushes, deployments, or moving another repo.
- Expected files: this checklist, business `.gitignore`, nested manifest, pointer README, system registry, and the stale atlas path note.
- Failure behavior: stop on collision, device mismatch, dirty source, process use, or identity mismatch.
- Exit criteria: only location contracts change.

## Phase 2: Red Tests

- Observable behavior: target becomes the Git root, old path becomes a pointer, registry reports target as `cloned_root`.
- Red probes: target Git root, pointer title, and target registry path.
- Expected failure: all probes fail before the move.
- Exit criteria: failures are limited to intended location state.

## Phase 3: Implementation

- Move the complete repository once, including `.git`.
- Create the old-path pointer and update exact boundary metadata.
- Do not edit dashboard source, survey data, remote, or deployment configuration.
- Exit criteria: payload exists only at target; old path is pointer-only.

## Phase 4: Green Tests And Refactor

- Rerun red probes unchanged.
- Verify inode, file/symlink count, branch, HEAD, upstream, and remote.
- Verify parent tracks only the pointer and ignores future payload.
- Exit criteria: all location and identity checks pass.

## Phase 5: Full Verification

- Run staged diff checks, registry inventory, and nested-boundary audit.
- Build/lint/debt scans are not applicable because source is unchanged and the dashboard is static HTML/JavaScript.
- Do not redeploy or change public visibility.
- Exit criteria: Git, filesystem, registry, pointer, and docs agree.

## Phase 6: Docs, Contracts, And Closure

- Accepted debt: legacy remote canonicalization and public-content review remain separate from this local path move.
- Definition of Done: the dashboard is an independent client app under `apps/clients`, with a business pointer and authoritative registry entry.

## Verification Results

- PASS: red location probes failed before the move and passed unchanged afterward.
- PASS: directory inode `285907407` and `.git` inode `285957672` are unchanged on device `16777234`.
- PASS: the repo contains 53 files after this checklist, 0 symlinks, clean dashboard source, and unchanged `main`/HEAD/upstream/origin.
- PASS: the old path is pointer-only, future payload is ignored, and the registry reports the target as `cloned_root`.
- PASS: workspace inventory reports 43 repos, 49 registry entries, 0 unregistered repos, and only the pre-existing external-path issue.
- PASS: no data, source, visibility, remote, deployment, push, or external state changed.
