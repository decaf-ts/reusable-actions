### How to Use

#### Call a shared workflow from a package repository

Reference reusable workflows by tag/branch (this repository's own workflows use `@master`; consumers
may pin a release tag such as `@v1`). Keep the caller file thin and pass secrets with `inherit`.

```yaml
name: "CI"

on:
  pull_request:
    branches: [ master, main ]
  workflow_dispatch:

jobs:
  build-test:
    uses: decaf-ts/reusable-actions/.github/workflows/jest-coverage.yaml@master
    secrets: inherit
```

Each decaf-ts package keeps four thin callers:

- `jest-coverage.yaml` — PR check (`npm ci` → `build:prod` → `coverage` → coverage report).
- `release-on-merge-pr.yml` — merged PR: bump version, commit, push tag; the tag fires
  `release-on-tag.yaml`.
- `release-on-tag.yaml` — tag push: Trivy + Snyk release gates → single build/test/coverage/docs
  pass → cached `release-artifacts-<sha>` → GitHub Release (created with a PAT).
- `publish-on-release.yaml` — triggered by `release: published`; restores the cached artifacts,
  deploys docs, and runs `npm publish --provenance` with OIDC trusted publishing. **Do not rename
  or move the publish step**: npm trusted publishing validates the calling workflow filename.

Representative release inputs:

| Input | Default | Description |
|-------|---------|-------------|
| `node_version` | `24` | Node.js used by gates, build, and tests. |
| `run-security-scans` | `true` | Run the Trivy + Snyk release gates. |
| `trivy-severity` | `HIGH,CRITICAL` | Trivy severity filter. |
| `snyk-severity-threshold` | `high` | Minimum Snyk severity that blocks the release. |
| `strict-out-of-sync` | `true` | Require lockfile to match `package.json`. |

`publish-on-release.yaml` inputs: `node_version` (`24`), `ref` (`""` = triggering ref),
`staged-publishing` (`false`), `deploy-docs` (`true`). Callers need `contents: read`,
`packages: read`, `id-token: write`, and `pages: write`.

#### Use a composite action in a workflow

```yaml
steps:
  - uses: decaf-ts/reusable-actions/actions/node-setup@master
    with:
      node-version: "24"
      install: "true"

  - uses: decaf-ts/reusable-actions/actions/trivy-gate@master
    with:
      scan-type: fs
      scan-ref: .
      severity: HIGH,CRITICAL
      exit-code: "1"
      output: trivy-report.json
```

Key composite action inputs:

- `node-setup`: `node-version` (`24`), `install` (`true`), `ref`, `fetch-depth` (`1`), `token`,
  `persist-credentials` (`true`), `registry-url`, `cache-dependency-path` (`**/package-lock.json`);
  output `cache-hit`.
- `trivy-gate`: `scan-type` (`fs`), `scan-ref` (`.`), `severity` (`HIGH,CRITICAL`), `exit-code` (`1`),
  `format` (`table`), `output` (`""`), `ignore-unfixed` (`true`), `db-cache` (`true`),
  `cache-key-suffix`; output `report-path`.
- `snyk-gate`: `fail` (`true`), `args`, `severity-threshold`, `fail-on` (`upgradable`),
  `strict-out-of-sync` (`true`), `sarif-file` (`snyk.sarif`).
- `renovate-dispatch`: `event-type` (`renovate-trigger`), `token`.
- `capacitor-android-build`: `node-version` (`24`), `java-version` (`21`), `build-type` (`debug`),
  `web-build-command` (`npm run web:build`), `android-platform` (`android`), `artifact-name`,
  `upload-artifacts` (`true`), `build-aab` (`false`), `tv-manifest` (`false`),
  `run-unit-tests` (`true`), `signing-enabled` (`false`), `keystore-file`, `keystore-base64`,
  `keystore-password`, `key-alias`, `key-password`.

#### FAQ / Known Issues

- **Why both a workflow and a composite action?** Composite actions are step sequences inlined into
  the calling job; reusable workflows are whole jobs. Use workflows for CI/release pipelines and
  composite actions for repeated steps inside a job.
- **Why does the Release need a PAT?** Releases created with `GITHUB_TOKEN` do not trigger the
  `release` event, so `publish-on-release.yaml` would never run. Use `GH_PAT`/`GH_TOKEN`/
  `CONSECUTIVE_ACTION_TRIGGER`.
- **Why must the publish caller stay `publish-on-release.yaml`?** With `workflow_call`, npm's OIDC
  trusted-publishing validation checks the *calling* workflow filename, which is configured per
  package as `publish-on-release.yaml`.
- **Where is coverage enforced?** Not in `jest-coverage.yaml`; `npm run coverage` runs Jest with the
  package's `workdocs/reports/jest.coverage.config.cjs`, whose `coverageThreshold` is the single
  source of truth. The PR coverage report is report-only.
- **Do failed security scans still publish?** No. `release-on-tag.yaml` runs Trivy + Snyk gates before
  build/test/docs and the GitHub Release; a gate or build failure prevents Release creation and
  therefore publish.
- **Can I pin by commit SHA?** Tag/branch references are preferred so Renovate can keep them
  current. If immutable references are required, pin to a release tag such as `@v1`.
- **Mobile workflows:** Android/TV appear in both `build-*.yml` and `publish-*.yml`; publishing
  targets (`google_play`, `fdroid`, `github_releases`, `app_store_connect`) are independently
  credential-gated — a missing store secret skips only that store.
