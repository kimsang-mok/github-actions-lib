# Miracode GitHub Actions Library

A reusable, **build-tool agnostic** CI + release pipeline.

Instead of a single script full of `if [ tool = maven ] … elif …`, each supported
build tool is implemented as its own set of **provider composite actions** that
share one uniform contract. The pipeline resolves the tool once and then routes
each stage to the matching provider through declarative `if:` conditions.

## Supported build tools

| Tool   | Detected by (in order)                                        | Runtime installed | Version read from                                           |
| ------ | ------------------------------------------------------------- | ----------------- | ----------------------------------------------------------- |
| maven  | `pom.xml`                                                     | JDK (temurin)     | `project.version` via `help:evaluate`                       |
| gradle | `build.gradle`, `build.gradle.kts`, `settings.gradle(.kts)`   | JDK (temurin)     | Gradle`project.version` (init script)                       |
| npm    | `package.json`                                                | Node.js           | `package.json` `version`                                    |
| python | `pyproject.toml`, `setup.py`, `setup.cfg`, `requirements.txt` | Python            | `pyproject.toml` / `setup.cfg` / `setup.py` / `__init__.py` |

Detection can be overridden with the `build-tool` input (`maven|gradle|npm|python`).

## Architecture

```
.github/actions/
  detect/                      # resolve build-tool (explicit or auto-detect)
  setup/{maven,gradle,npm,python}/        # install runtime
  version/{maven,gradle,npm,python}/      # resolve group/artifact/version + image tag
  build/{maven,gradle,npm,python}/        # build + test + upload reports
  version-bump/{maven,gradle,npm,python}/ # write a version into the manifest
  initialization/              # orchestrator: checkout + routed setup + routed version
  docker-build/                # checkout + routed build + docker build/push
  docker-promote/              # re-tag & push an existing image
  release/                     # git-flow release finish (routes version-bump)
  release-in-place/            # release commits + tag on the current branch
  post-process/                # always-run summary / notification
```

Every provider implements the same **uniform contract**, so the workflow is
tool-agnostic:

- `setup/<tool>` — inputs `runtime-version`, `working-directory`
- `version/<tool>` — outputs `group-id`, `artifact-id`, `version`, `image-tag`
- `build/<tool>` — inputs `working-directory`, `skip-tests`
- `version-bump/<tool>` — inputs `version`, `working-directory`

The only place branching is unavoidable is `detect/` — it decides _which_
provider to use. The providers themselves contain no build-tool branching.

## Usage

```yaml
name: Release
on:
  push:
    branches: [main]

jobs:
  ci:
    uses: kimsang-mok/github-actions-lib/.github/workflows/ci-release.yml@main
    with:
      image-name: my-org/my-app
      # build-tool: auto      # or maven | gradle | npm | python
      # runtime-version: '21' # JDK / Node / Python version (per-tool default otherwise)
      # working-directory: .
      # release-mode: git-flow  # or in-place | none (see "Release modes")
      # release-branch: main    # git-flow only
      # develop-branch: develop # git-flow only
    secrets: inherit # needs REGISTRY_USERNAME, REGISTRY_PASSWORD (+ RELEASE_GIT_TOKEN)
```

Add a `Dockerfile` (path configurable via the `dockerfile` input) in
`working-directory` that packages the built artifact.

### Inputs

| Input               | Default      | Description                                               |
| ------------------- | ------------ | --------------------------------------------------------- |
| `build-tool`        | `auto`       | `maven` \| `gradle` \| `npm` \| `python` \| `auto`        |
| `runtime-version`   | `""`         | JDK / Node / Python version (empty = provider default)    |
| `java-version`      | `""`         | Deprecated alias, used as a fallback for`runtime-version` |
| `working-directory` | `.`          | Folder containing the build manifest                      |
| `image-name`        | (required)   | Image name without registry/tag                           |
| `registry`          | `ghcr.io`    | Container registry host                                   |
| `dockerfile`        | `Dockerfile` | Dockerfile path, relative to`working-directory`           |
| `release-mode`      | `git-flow`   | `git-flow` \| `in-place` \| `none` (see Release modes)     |
| `release-version`   | `""`         | Explicit release version (empty = strip `-SNAPSHOT`)      |
| `next-snapshot-version` | `""`     | Explicit next snapshot (empty = patch + 1)                |
| `release-branch`    | `main`       | git-flow only: receives the released version              |
| `develop-branch`    | `develop`    | git-flow only: receives the next development snapshot     |
| `skip-tests`        | `true`       | Skip unit tests during the build stage                    |
| `skip-promote`      | `false`      | Skip the docker promote stage                             |

### Secrets

| Secret              | Required | Description                                      |
| ------------------- | -------- | ------------------------------------------------ |
| `REGISTRY_USERNAME` | yes      | Container registry username                      |
| `REGISTRY_PASSWORD` | yes      | Container registry password/token                |
| `RELEASE_GIT_TOKEN` | no       | PAT used to push tags/merges (else GITHUB_TOKEN) |
| `NOTIFY_WEBHOOK`    | no       | Webhook called by the post stage                 |

### Outputs

| Output             | Description                      |
| ------------------ | -------------------------------- |
| `build-tool`       | Resolved build tool              |
| `version`          | Project version                  |
| `image-ref`        | Pushed CI image reference        |
| `released-version` | Version released by the pipeline |

## Release modes

| `release-mode` | What the release stage does |
| -------------- | --------------------------- |
| `git-flow`     | Default. Cuts `release/<version>` from `develop-branch`, stamps the release version, merges into `release-branch` and tags, merges back into `develop-branch` and bumps it to the next snapshot. |
| `in-place`     | Works directly on the branch being built, no other branches or merges. Two commits - `release version X` and `update snapshot version Y` - and an annotated tag `vX` on the first, pushed atomically. |
| `none`         | Build and push the CI image only. No git writes, no promote. |

`in-place` notes:

- Both commits carry `[skip ci]` so they do not re-trigger a `push` pipeline.
- The token (`RELEASE_GIT_TOKEN`, else `GITHUB_TOKEN`) must be allowed to push
  directly to the branch; a branch that requires PRs needs a bypass rule.
- The run must be on a branch, and the run fails if tag `vX` already exists.
- The CI image is built before the release commits, so it contains the
  `-SNAPSHOT` build; it is then promoted to the bare release version.

## Manual runs

Callers can add `workflow_dispatch` (see `examples/`) to get a **Run workflow**
button, or run `gh workflow run <name> --ref <branch> -f release-version=1.2.0`.
The release is cut from the branch selected in the dropdown (in-place) or from
`develop-branch` (git-flow).

## Conventions

- **Version must be set** in the project manifest (Gradle: `version =` in
  `gradle.properties`/`build.gradle`; Python: a static `version`).
- **Image tag** is `<version>-<short-sha>`; the release stage promotes it to the
  bare released version plus `latest`.
- **Test reports** are uploaded from the provider-specific location
  (`target/surefire-reports`, `build/test-results`, `junit.xml`).
- The default `git-flow` release mode assumes a `develop` branch and a
  `release/<version>` branch that is merged into `main` and back into
  `develop`. Use `release-mode: in-place` if you do not have this layout.

## Notes / limitations

- Detection order is `maven > gradle > npm > python`; set `build-tool`
  explicitly if a repo contains more than one manifest.
- `-SNAPSHOT` release suffixes are valid npm prereleases; the released version
  is the current version with any `-SNAPSHOT` suffix stripped.
- The pipeline references composite actions with relative paths
  (`$/.github/actions/...`), which resolve against this repository.
