Repo-specific companion to **[Release Process](https://github.com/IN-CORE/IN-CORE/wiki/IN%E2%80%90CORE-Release-Process)**, which has the
branch model, squash rules, CHANGELOG format, semver guide and tagging convention. Read
that first; this page only records what is different here.

| | |
| --- | --- |
| Branches | `develop` (default), `main` |
| Release branch form | `release-<version>` — e.g. `release-1.2.0` |
| Tag form | `v1.2.0` |
| Latest release | v1.2.0 |
| Version source of truth | `package.json` → `version` |
| Published as | Docker image |
| CI publish trigger | push (`docker.yaml`) |

## Pre-release naming

Historical pre-releases used `v1.0.0.alpha.4`, `v1.0.0.beta.1` and branches
`release-alpha-1` … `release-beta-1`. **Neither sorts correctly.** Use the IN-CORE
convention instead: `v1.3.0rc1`, `v1.3.0rc2`.

## Before releasing

- **`npm test` is broken.** It invokes `react-scripts test`, but `react-scripts` is not a
  dependency — the build moved to esbuild and the test script was never updated. There is
  currently no working test suite here. What does work, and what CI checks:
  ```bash
  npm run lint
  npm run type-check
  npm run build
  ```
- Building needs GitHub Packages auth for the `@ncsa` scope:
  ```bash
  echo "@ncsa:registry=https://npm.pkg.github.com/" >> ~/.npmrc
  echo "//npm.pkg.github.com/:_authToken=<PAT with read:packages>" >> ~/.npmrc
  ```
  CI uses the `GEO_EXPLORER_GITHUB_TOKEN` secret.
- Commit both `package.json` and `package-lock.json`.
- Verification is manual until a test suite exists. Exercise workflow submission and re-submission against the dev deployment before tagging.
