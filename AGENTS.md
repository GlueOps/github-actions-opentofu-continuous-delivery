# AGENTS.md

GlueOps/github-actions-opentofu-continuous-delivery is a composite GitHub Action for OpenTofu. Pull requests plan and get a sticky plan comment. On `main` it plans, waits for a manual approval on an issue, then applies. It wraps Daniel Flook's [dflook/tofu-*](https://github.com/dflook/terraform-github-actions) actions and [GlueOps/manual-approval](https://github.com/GlueOps/manual-approval), a fork of trstringer/manual-approval.

## Repo map

| Path | What it is |
|---|---|
| `action.yml` | The composite action: version detection, plan, plan artifact, PR comment and approval-issue bodies, approval gate, apply. |
| `test/` | Local-backend fixtures (`null_resource`) used by the integration test; `test/no-lock` has no lock file on purpose. |
| `.github/workflows/integration-test.yml` | Runs the action (`uses: ./`) on PRs and pushes to `main`. |
| `.github/workflows/release-please.yaml`, `release-please-config.json`, `.release-please-manifest.json`, `CHANGELOG.md` | Release automation, owned by release-please. |
| `.github/configs/`, `.github/release.yml` | Synced from a shared GlueOps repo; local edits get overwritten. |

## Build and test

There is nothing to build. The integration test runs on every PR; read its results on the PR. It uses auto-apply, so it never covers the approval gate. Test approval changes by hand in a throwaway repo: approve, deny, timeout and cancel.

## Rules

- **Keep the approval step.** Apply on `main` must stay behind the approval step unless `ENABLE_DANGEROUS_AUTO_APPLY_MODE` is on.
- **Pin everything.** Actions by full commit SHA with a `# vX.Y.Z` comment; the approval image by `tag@sha256:` digest. Renovate updates both.
- **Credits stay.** Keep the credits to Daniel Flook and Thomas Stringer (trstringer/manual-approval) in `README.md`.
- **The approval-issue body file** must live under `GITHUB_WORKSPACE` (a Docker step can't read `RUNNER_TEMP`). It holds the plan, so the cleanup step removes it.
- **Commits.** Conventional Commits; squash merge, so the PR title is the commit. Breaking changes for consumers use `feat!:`.

## Decisions

- **Prebuilt approval image** (`docker://ghcr.repo.gpkg.io/glueops/manual-approval:vX.Y.Z@sha256:…`, pulled through the `ghcr.repo.gpkg.io` proxy for ghcr.io), not `uses: GlueOps/manual-approval@<sha>`, which builds the image at every job setup.
- **Approver is `github.actor`** with `minimum-approvals: 1` and the initiator allowed to approve. A bot-triggered run can't be approved and times out.
- **Approval timeout** defaults to 15 minutes (`approval_timeout_minutes`); empty waits until the job times out.
