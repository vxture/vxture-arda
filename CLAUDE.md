## Design system version policy - owner instruction 2026-12-01

- Package: `@vxture/design-system`; approved exact version: `2.0.0`.
- Keep the application manifest and pnpm lockfile importer pinned to this exact version.
- Do not use caret, tilde, wildcard, latest, workspace substitution, or a floating Git reference for this package.
- Upgrade DS only after an explicit user instruction authorizing a DS upgrade; routine feature work, dependency maintenance, security sweeps and automated update proposals do not authorize an upgrade.
- Do not align this product with another product's DS version without that explicit instruction.
- Dependabot must continue to ignore DS updates. On an explicitly authorized upgrade, update the exact manifest and lockfile together and run the relevant compatibility checks.

# Arda Repository Standards

## Current owner scope - 2026-11-24

Read docs/90-memory/20-platform-integration-handoff.md first for platform ownership, post-delivery verification and the user-paused I1 scope.

Only integration closure I0-I6 is active:
docs/70-workplan/70-integration-closure-20261123.md.
Old product functions will be rebuilt; stop Curator/source/quality feature work
and old-feature acceptance. Keep Accounts,authorization/roles/messages,managed
configuration/domains,subscriptions/C2/C3/gauge/lifecycle/OBO and handoff.
Current production:v0.13.7/2827161. Platform code,server variables,manual edge
routes and real customer privileges are outside this task.

Authoritative working agreement for this repo. The goal is a clean, predictable
branch and deploy flow with no direct human writes to protected branches.

Arda is a single Next.js destination app: an OIDC relying party against
accounts.vxture.com that gates users by subscription tier (free/starter/pro/
business/enterprise) and lands them on a configurable default page. It ships
as one owned image (`arda-app`) into two environments (beta + prod).

Topology is two-host. The shared vxture public edge (edge host) terminates TLS
with a certificate covering the selected public domain and reverse-proxies over tailscale to
ARDA_DEPLOY_HOST, which is private compute (tailnet-only, no public IP) running
`arda-app` + `arda-redis` + `arda-db` only. Platform product configuration owns
domain, callbacks, webhook registration and generated edge routing. Do not
change platform server variables or manually install product vhosts for integration.
Arda's own non-secret connection settings ship through its normal deployment
profiles in `deploy/config/`; product secrets remain in the existing secret store.
The files in `configs/edge/*.conf` are legacy references. There is no on-host
TLS or nginx in this repo - the app is published on ARDA_DEPLOY_HOST's tailnet
(`APP_PUBLISH_PORT`, prod 3230 / beta 3231) and the edge is the only TLS hop.

## Branch model

Single long-lived branch: `main` (trunk-based). Deploys are NOT tied to merges -
they are triggered only by pushing a release tag, which also selects the
environment:

- `main` - the only integration branch. All feature work merges here via PR.
  Merging to `main` does NOT deploy anything by itself.
- `beta-YYYYMMDD.N` tag - deploys the beta stack (`beta-arda.vxture.com`,
  `/srv/md1/arda-beta`). No approval gate.
- `vX.Y.Z` tag - deploys the prod stack (`arda.ruyin.work`, `/srv/md0/arda`).
  Gated by a required reviewer on the `production` GitHub Environment
  (stonesmoker) - the deploy job pauses until approved.
- `claude-memory` - independent Claude memory versioning line. NOT part of the
  product pipeline; never merge it into `main`.

Always branch off `origin/main`, never off a stale local branch.

## How to make a change (the only path)

1. `git fetch origin && git switch -c <feature> origin/main`
2. Commit work on the feature branch.
3. Open a PR into `main`. Direct `git push origin main` is BLOCKED by ruleset
   (must go through a PR, and the `quality-gate` check must pass).
4. CI `quality-gate` runs on the PR. Squash-merge once green; the branch is
   auto-deleted on merge. This does not deploy anything.
5. When ready to release, cut a tag from the commit you want deployed and push
   it - that push is what triggers a deploy:
   - Beta: `git tag beta-$(date +%Y%m%d).1 && git push origin beta-$(date +%Y%m%d).1`
   - Production (after beta is validated): `git tag vX.Y.Z && git push origin vX.Y.Z`,
     then approve the `production` environment's pending deployment request in
     GitHub.

Squash merge only (merge commits and rebase merges are disabled) to keep a
linear history.

## Branch protection (GitHub Rulesets, not legacy protection)

Enforced via repo Rulesets (`gh api repos/vxture/vxture-arda/rulesets`). Legacy
`branches/*/protection` returns 404 - do not look there.

- `main` (single ruleset): require PR (0 approvals - checks gate merges, not
  human review), require `quality-gate`, `build`, `audit` and `gitleaks`
  status checks (strict / up-to-date with base), block deletion, block
  non-fast-forward, require linear history, squash-only merges.
- `production` GitHub Environment: required reviewer (stonesmoker) - every
  `v*.*.*` tag deploy pauses here until approved.
- `beta` GitHub Environment: no reviewer gate - a `beta-*` tag deploys
  immediately once its build finishes.

## CI/CD pipeline

```
feature -> PR to main -> ci (quality-gate) -> squash-merge to main
  (no automatic deploy on merge)

git push origin beta-YYYYMMDD.N
  -> deploy.yml: detect(beta) -> docker-build (arda-app) -> deploy beta stack (/srv/md1/arda-beta)

git push origin vX.Y.Z
  -> deploy.yml: detect(production) -> [pause for required-reviewer approval]
       -> docker-build (retag-by-digest if this commit was already built under
          a prior tag) -> deploy prod stack (/srv/md0/arda)
```

Workflows: `.github/workflows/{ci,build,deploy}.yml`. `deploy.yml` triggers only
on tag push (`beta-*` -> beta, `v*.*.*` -> production) and calls `build.yml` via
`workflow_call` before deploying - build and deploy run in one workflow run, so
build always finishes before deploy starts (no separate wait-for-build polling
needed, unlike a two-independently-tag-triggered-workflows split). `ci.yml`
triggers on PRs to `main` and on `push:main` (org governance #1: the squash
commit that lands on main is a new SHA, so it gets its own gate run); it does
NOT deploy. Every image
build publishes both an immutable `sha-<short>` tag (what deploy actually pulls
by, and what the skip-rebuild-if-unchanged dedup checks across tags) and the
exact release tag name (`beta-YYYYMMDD.N` / `vX.Y.Z`, for human/audit
reference). Deploy internals live under `deploy/`.

Additional workflows: `rollback.yml` (manual, `workflow_dispatch`) re-points a
stack at a previously built `sha-<short>` image without rebuilding - same
production approval gate as a normal deploy. `db-init.yml` (manual) is the
ONLY pipeline allowed to touch DB structure: `verify`/`roles`/`migrate`/
`apply`/`reset` actions (`migrate` applies idempotent `ddl/incr/*.sql`
increments to a live schema), `confirm=yes` + `expected_sha` pin, routed through the target
GitHub Environment so production runs pause for approval. `codeql.yml` runs SAST on the
TypeScript/JavaScript source (PR/push to `main` + weekly schedule).
`seed-demo-data.yml` (manual) loads demo/sample catalog data into a workspace
for evaluation - not product data, not part of the release pipeline.
`build.yml` also runs a report-only trivy vulnerability scan of the built
image (SARIF -> Security tab, never blocks). `deploy.yml`/`seed-demo-data.yml`/
`rollback.yml` share their tailnet-join + SSH-key-prep steps via the
`.github/actions/tailnet-ssh-connect` composite action - it takes every value
as an input from the caller's own secrets/vars, never stores credentials
itself. `.github/dependabot.yml` covers the pnpm workspace (`@vxture/*` grouped
and excluded from auto-bump - that moves on its own release cadence) and
GitHub Actions versions.

`quality-gate`, `build`, `audit` and `gitleaks` must all pass before any merge
to `main`. None of them runs on a tag push - cutting a release tag ships
whatever is already at that commit on `main`, it does not re-verify the gates.
`quality-gate` aggregates:
- static script checks (`bash -n`, `python -m compileall`,
  `scripts/checks/06-check-deploy-contracts.py`, `git diff --check`)
- `build`: portal type-check and production build (`@arda/app`) - also its
  own required check
- DS-usage check (`scripts/checks/09-check-ds-usage.py`, strict)
- docs numbering guardrail (`scripts/guardrails/check-docs-numbering.mjs`,
  strict): every `.md` under `docs/` must carry a taxonomy number (`NN-`,
  `{kind}_{domain}_{NNN}_`, `ADR-NNN`/`TD-NNN`); unnumbered = temporary =
  blocked. The legacy `arda-{sub}-NNN-` hyphen form is grandfathered for the
  existing docs frozen in `scripts/guardrails/docs-numbering-legacy.txt` only;
  new domain docs must use the org underscore family (rectification E1)
- `docker compose --env-file .env.example config` validation

`audit` is a separate required check: `osv-scanner` (pinned binary) scans
`portals/pnpm-lock.yaml` for known dependency vulnerabilities, hard-blocking
on any new finding. Exceptions (dev-only/build-time-only transitive deps that
never reach the deployed image) are recorded in `.osv-scanner.toml` with a
reason, per-package-version - never suppressed by removing the check.

`gitleaks` is a separate required check (`.github/workflows/secret-scan.yml`):
pinned gitleaks binary, full-history `detect` scan, rules and allowlist in
`.gitleaks.toml`. It is CI layer 2 of the org's four-layer secret hygiene;
layer 3 is the local pre-commit hook in `.husky/pre-commit` - wire it once per
clone with `git config core.hooksPath .husky` (and install gitleaks locally,
e.g. `scoop install gitleaks`).

## Repository hygiene

- Keep the working tree clean; do not commit local runtime artifacts
  (`.env`, `.env.bak.*`, generated data, certs, caches) - they are git-ignored
  and skipped by contract scans on purpose.
- After a deploy/merge, prune stale remotes: `git fetch --prune`. Local `main`
  may drift; realign with `git reset --hard origin/main`.
- Squash merges make `git branch -d` report merged branches as "not fully
  merged"; use `-D` after confirming the PR is MERGED via `gh pr view`.

## Contract checks - do not break these

`scripts/checks/06-check-deploy-contracts.py` enforces deployment safety
invariants and an ASCII-only rule over source/doc paths (`.github`, `configs`,
`scripts`, `services`, `deploy`, `portals`, `docs`, plus the root meta files:
`.gitignore`, `.editorconfig`, `.gitattributes`, `.npmrc`, `.gitleaks.toml`,
`CLAUDE.md`, `README.md`). In those paths use ASCII only - no em-dashes, smart
quotes, or non-ASCII characters, or `quality-gate` fails.

`scripts/checks/09-check-ds-usage.py` enforces strict design-system usage: app
UI must consume `@vxture/design-system` primitives rather than re-implementing
them. Raw ad-hoc styling that bypasses the DS fails the gate.

Database structure is DDL-owned (org governance #7): the single authority is
the hand-written SQL under `deploy/database/ddl/` (`00_baseline.sql` +
`97_service_role.sql` least-privilege `arda_svc` role + `98_column_locks.sql`
UPDATE column whitelist). `portals/app/prisma/schema.prisma` remains the
client-generation source and MUST stay in lockstep with the DDL -
`scripts/guardrails/check-data-architecture.mjs` (in quality-gate) enforces
tables/columns/enums parity, anchor-column locks and seed idempotency. The
container entrypoint never migrates; the regular deploy chain never touches
schema; every structure change ships as an idempotent numbered ddl increment
(`ADD COLUMN IF NOT EXISTS`) applied via the `db-init.yml` workflow. Adding a
writable column requires updating the `98_column_locks.sql` whitelist or the
service role's writes fail with permission denied. Local dev uses
`prisma db push` (there is no migrations directory).

`docs/` follows the org docs taxonomy (vxture-platform
`docs/10-standards/070-docs-taxonomy.md`): top-level decades `00-meta` /
`10-standards` / `20-specs` / `30-design` / `40-implementation` /
`50-deployment` / `60-operations` / `70-workplan` / `80-liaison` /
`90-memory`; map in `docs/00-meta/00-index.md`. Numbered = formal, unnumbered
= temporary (delete or number it) - enforced by the docs numbering guardrail
above. ADRs live in `docs/30-design/decisions/` with stable append-only IDs.

Deploy contracts hold the one-image, two-stack reality: the build emits exactly
`arda-app`; prod resolves to `/srv/md0/arda` and beta to `/srv/md1/arda-beta` on
ARDA_DEPLOY_HOST; the two stacks must not share runtime state. TLS and the public
domain live on the shared public edge (SAN coverage must include `arda.ruyin.work` for prod);
platform configuration owns routing and arda runs no
on-host TLS or nginx.

## Operational gotchas

- `docker-build` intermittently fails at "Set up Docker Buildx" (infra flake,
  not code). Re-run with `gh run rerun <run-id> --failed`; success re-fires the
  rest of that `deploy.yml` run.
- `docker-build` and `deploy` run inside the same `deploy.yml` workflow run
  (`deploy` job `needs: call-build`, which is `build.yml` invoked via
  `workflow_call`). Do not split them into two independently tag-triggered
  workflows without re-adding a wait-for-build polling step - the single-run
  structure is what guarantees build finishes before deploy starts.
- Pushing a `beta-*` tag deploys beta immediately, with no approval gate.
  Pushing a `v*.*.*` tag deploys production only after stonesmoker approves the
  pending deployment request on the `production` GitHub Environment.
- ARDA_DEPLOY_HOST shares a tailscale segment with the edge host; deploys target ARDA_DEPLOY_HOST
  by its tailscale IP. Prod and beta are separate stacks on the same host -
  never point one stack's `.env` or data dir at the other.
