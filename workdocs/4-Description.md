### Description

`@decaf-ts/reusable-actions` is a private workspace repository that centralizes the GitHub Actions
logic shared by decaf-ts packages. Consumer repositories keep thin caller workflows under their own
`.github/workflows/` and delegate the real work here, so CI/CD, security scanning, release gates,
publishing, and mobile builds stay consistent without copy-pasted job definitions.

It exposes two kinds of reuse primitives:

- **Reusable workflows** under `.github/workflows/` (`on: workflow_call`), invoked with
  `uses: decaf-ts/reusable-actions/.github/workflows/<file>@<ref>`. GitHub schedules these as
  their own workflow runs.
- **Composite actions** under `actions/<name>/action.yml`, invoked as steps with
  `uses: decaf-ts/reusable-actions/actions/<name>@<ref>`. They are inlined into the calling job
  (no extra runner start, scheduling, or billing) and remove duplicated checkout/setup/scan blocks.

#### Shared workflows

- Build/test/release: `jest-coverage.yaml`, `release-on-merge-pr.yml`, `release-on-tag.yaml`,
  `publish-on-release.yaml`, `docker-publish.yml`.
- Security/automation: `codeql-analysis.yml`, `snyk-analysis.yaml`, `trivy-scan.yml`, `renovate.yml`,
  `auto-merge-renovate.yml`, `bug-in-progress.yml`, `bug-pull-request.yml`.
- Mobile/Capacitor: `build-android.yml`, `build-ios.yml`, `build-tv.yml`, `publish-android.yml`,
  `publish-ios.yml`, `publish-tv.yml`.

#### Composite actions

| Action | Purpose |
|--------|---------|
| `actions/node-setup` | Checkout + `setup-node` with built-in npm cache + optional `npm ci`. |
| `actions/trivy-gate` | Trivy scan with cached vulnerability DB, optional report output, configurable exit code. |
| `actions/snyk-gate` | Snyk scan with a `fail` toggle (gate vs report-only) and SARIF output. |
| `actions/renovate-dispatch` | `repository_dispatch` helper with a configurable event type and token guard. |
| `actions/capacitor-android-build` | Capacitor web build + Android APK/AAB assembly, optional TV manifest patch and release signing. |

> Consumer documentation is maintained in the repository's top-level `README.md`. These workdocs
> sources hold the same basic usage/FAQ reference; the repo is private and has no `docs` build script.
