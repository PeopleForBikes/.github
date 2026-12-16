# Reusable workflows

The workflows of this folder are [reusable workflows]: they run only when a
workflow of another repository calls them, never on the pushes or pull requests
of this one.

| Workflow                                                | Purpose                                                    |
| :------------------------------------------------------ | :--------------------------------------------------------- |
| [check-labels](#check-labels)                           | Check the label combinations of a pull request             |
| [ci-node](#ci-node)                                     | Lint, test and build a Node.js project (npm or pnpm)       |
| [ci-python-uv](#ci-python-uv)                           | Lint, test and build the docs of a Python project with uv  |
| [ci-python](#ci-python)                                 | Same as `ci-python-uv`, with Poetry                        |
| [ci-rust](#ci-rust)                                     | Format, lint, document, test and build a Rust workspace    |
| [docker-build-publish-ghcr](#docker-build-publish-ghcr) | Build a Docker image and publish it to GHCR and/or AWS ECR |
| [docs-zola](#docs-zola)                                 | Lint and build a Zola site, and deploy it to GitHub Pages  |
| [lambda-deploy-rust](#lambda-deploy-rust)               | Build Rust lambdas with cargo lambda and deploy them       |
| [lint-docs](#lint-docs)                                 | Lint the Markdown files and check the spelling             |
| [release-python-uv](#release-python-uv)                 | Publish the docs and the GitHub release of a uv project    |
| [release-python](#release-python)                       | Same as `release-python-uv`, with Poetry                   |

## Calling a workflow

A repository calls a workflow from a job of its own workflow:

```yaml
jobs:
  ci:
    uses: PeopleForBikes/.github/.github/workflows/ci-python-uv.yml@main
```

This repository has no tags: callers reference `@main`, so a change merged here
takes effect in every calling repository at once.

A called workflow runs in the context of the calling repository: its checkouts,
`just` recipes and file paths all refer to the caller. Each workflow below
states what it expects from the caller: the files, the recipes or scripts it
runs, and the events it supports. The recipe and script names are fixed.

### Permissions

A called workflow cannot have more permissions than its caller grants. A
workflow that requests more fails the caller at startup, even for a job that
would be skipped. Each workflow below lists the permissions its caller must
grant, in the caller's `permissions` block, at the workflow or the job level.

Every checkout uses `persist-credentials: false`: the token is not kept in the
checked-out repository.

### Caching

The CI workflows cache the dependencies. The release workflows do not: a cache
created on a tag is not visible to other tags, and a release must not be built
from files left by an earlier run.

## check-labels

Fails a pull request whose labels break one of these rules:

1. `ai/assisted` and `ai/authored` are never both set.
2. `review/human` is set only with `ai/assisted` or `ai/authored`.
3. A pull request labeled `ai/assisted` or `ai/authored` needs `review/human`.
4. A pull request labeled `ai/needs-human` or `status/do-not-merge` fails.

Each error names the rule and the label to add or remove. The rules are the same
for every repository, and the workflow has no inputs: change the rules here. The
labels are matched by name, exactly: a label renamed in
[labels.yml](../labels.yml) must be renamed in this workflow too.

**Permissions**: `contents: read`.

**Caller contract**:

- The caller is triggered by `pull_request`, with the `opened`, `reopened`,
  `labeled`, `unlabeled`, `ready_for_review` and `synchronize` types. The check
  fails on any other event, `pull_request_target` included.
- The labels come from the event payload, without checkout, token or secret, so
  the check is safe on pull requests from forks.
- A new run cancels the run in progress for the same pull request.
- The check blocks a merge only once its job is a required status check of the
  default branch, in a ruleset or in branch protection. With the caller below,
  the check is named `labels / labels`. [Kodiak](../kodiak.md) and GitHub's
  auto-merge both wait for required checks.

```yaml
name: labels

on:
  pull_request:
    types: [opened, reopened, labeled, unlabeled, ready_for_review, synchronize]

permissions:
  contents: read

jobs:
  labels:
    uses: PeopleForBikes/.github/.github/workflows/check-labels.yml@main
```

## ci-node

Runs three jobs, from `working-directory`: `lint` (the `lint` script), `test`
(the `test` script, if there is one) and `build` (the `build` script, whose
output can be uploaded as an artifact).

| Input               | Default | Description                                                                                                  |
| :------------------ | :------ | :----------------------------------------------------------------------------------------------------------- |
| `package-manager`   | `npm`   | `npm` or `pnpm`                                                                                              |
| `pnpm-version`      | `""`    | Version of pnpm. Must be empty when `package.json` has a `packageManager` field, and is required otherwise.  |
| `node-version`      | `lts/*` | Version of Node.js                                                                                           |
| `node-version-file` | `""`    | File with the version of Node.js (e.g. `.nvmrc`), from the root of the repository. Overrides `node-version`. |
| `working-directory` | `.`     | Path of the project, from the root of the repository                                                         |
| `artifact-path`     | `""`    | Path of the build output, from `working-directory`, to upload as the `site` artifact. Nothing if empty.      |

**Permissions**: `contents: read`.

**Caller contract**:

- A `package.json` in `working-directory`, with `lint` and `build` scripts, and
  an optional `test` script.
- An up-to-date lock file in `working-directory`: `package-lock.json`, installed
  with `npm ci`, or `pnpm-lock.yaml`, installed with
  `pnpm install --frozen-lockfile`.
- With pnpm, the pnpm version comes either from the `packageManager` field of
  `package.json` or from `pnpm-version`, never from both.
- With `artifact-path`, the build output is uploaded as the `site` artifact, for
  a job of the caller that needs this one to publish it. The upload fails if the
  path holds no file.

```yaml
permissions:
  contents: read

jobs:
  ci:
    uses: PeopleForBikes/.github/.github/workflows/ci-node.yml@main
    with:
      package-manager: pnpm
      node-version-file: .nvmrc
```

## ci-python-uv

Runs two jobs:

- `lint`: checks that `uv.lock` is in sync (`uv lock --check`), then runs
  `just lint-md`, `just lint-python` and `just docs`.
- `test`: runs `just test`.

Both install the Python version of the project (`uv python install`) and the
dependencies with `uv sync --all-extras --dev`. Graphviz is installed for the
docs. The workflow has no inputs.

**Permissions**: `contents: read`.

**Caller contract**:

- A `uv.lock` in sync with `pyproject.toml`.
- A justfile with the `lint-md`, `lint-python`, `docs` and `test` recipes.

```yaml
permissions:
  contents: read

jobs:
  ci:
    uses: PeopleForBikes/.github/.github/workflows/ci-python-uv.yml@main
```

## ci-python

The Poetry variant of [ci-python-uv](#ci-python-uv): the same `lint` and `test`
jobs and recipes, with Python 3.13 and the dependencies installed with
`poetry install`. The workflow has no inputs.

**Permissions**: `contents: read`.

**Caller contract**: a Poetry project, and a justfile with the `lint-md`,
`lint-python`, `docs` and `test` recipes.

```yaml
permissions:
  contents: read

jobs:
  ci:
    uses: PeopleForBikes/.github/.github/workflows/ci-python.yml@main
```

## ci-rust

Runs three jobs on the whole workspace, with the stable toolchain and cargo
directly, without `just`:

- `lint`: `cargo fmt --all --check`, then
  `cargo clippy --workspace --all-targets -- -D warnings`, then
  `cargo doc --workspace --no-deps`.
- `test`: `cargo test --workspace`.
- `build`: `cargo build --workspace`.

| Input            | Default | Description                                                                                 |
| :--------------- | :------ | :------------------------------------------------------------------------------------------ |
| `clippy-exclude` | `""`    | Names of the workspace packages clippy must skip (e.g. generated code), separated by spaces |

**Permissions**: `contents: read`.

**Caller contract**:

- A Cargo workspace or package at the root of the repository.
- Clippy warnings are errors, in tests and examples too: `--all-targets` lints
  them. A package that cannot meet this, such as generated code, goes in
  `clippy-exclude`.

```yaml
permissions:
  contents: read

jobs:
  ci:
    uses: PeopleForBikes/.github/.github/workflows/ci-rust.yml@main
    with:
      clippy-exclude: my-generated-client
```

## docker-build-publish-ghcr

Despite its name, builds the image of the `Dockerfile` at the root of the
repository and publishes it to GHCR, to AWS ECR, to both, or to neither: with
neither `push-to-ghcr` nor `push-to-ecr`, it only checks that the image builds.
The image tags follow the event, as [docker/metadata-action] derives them: the
branch, the tag or the pull request.

| Input          | Default                   | Description                                                                                       |
| :------------- | :------------------------ | :------------------------------------------------------------------------------------------------ |
| `push-to-ghcr` | `false`                   | Publish the image to `ghcr.io/<owner>/<repository>`                                               |
| `push-to-ecr`  | `false`                   | Publish the image to the AWS ECR repository named after the GitHub repository                     |
| `aws-region`   | none                      | AWS region of the ECR registry. Required with `push-to-ecr`.                                      |
| `use-latest`   | `false`                   | Also tag the image `latest`                                                                       |
| `platforms`    | `linux/amd64,linux/arm64` | Platforms to build the image for, separated by commas                                             |
| `use-cache`    | `false`                   | Cache the image layers in GHCR, under the `buildcache` tag. Written only when publishing to GHCR. |

| Secret        | Description                                                                              |
| :------------ | :--------------------------------------------------------------------------------------- |
| `github-role` | ARN of the AWS role assumed through OIDC to publish to ECR. Required with `push-to-ecr`. |

**Permissions**: the workflow requests none, and inherits the caller's:
`contents: read`, plus `packages: write` to publish to GHCR, and
`id-token: write` to publish to ECR.

**Caller contract**:

- A `Dockerfile` at the root of the repository.
- To publish to ECR, an ECR repository with the same name as the GitHub
  repository, and an AWS role that GitHub can assume through OIDC and that can
  push to it.
- `use-cache` stores the layers in GHCR rather than in the GitHub Actions cache,
  because images are usually published from tags, and an Actions cache created
  on a tag is not visible to other tags. It is opt-in: a cached layer is reused
  until its instructions or inputs change, so the packages an `apt-get` or a
  `git clone` installed in it are not refreshed.

```yaml
on:
  push:
    tags: ["*"]

permissions:
  contents: read
  packages: write
  id-token: write

jobs:
  docker:
    uses: PeopleForBikes/.github/.github/workflows/docker-build-publish-ghcr.yml@main
    with:
      push-to-ghcr: true
      push-to-ecr: true
      aws-region: us-west-2
    secrets:
      github-role: ${{ secrets.AWS_GITHUB_ROLE_ARN }}
```

## docs-zola

Runs three jobs:

- `lint`: `just lint-sass`, `just lint-md` and `just lint-spellcheck`.
- `build`: builds the [Zola] site of `build-dir`, and uploads
  `<build-dir>/public` as the `site` artifact.
- `deploy`: only on `refs/heads/main`, once `lint` and `build` succeeded,
  publishes the `site` artifact to GitHub Pages, in the `gh-pages` branch, as a
  single commit. Deployments run one at a time: a deployment in progress is
  never cancelled.

| Input       | Default | Description                                            |
| :---------- | :------ | :----------------------------------------------------- |
| `build-dir` | `.`     | Path of the Zola site, from the root of the repository |

**Permissions**: `lint` and `build` request `contents: read`. `deploy` requests
none and inherits the caller's: it needs `contents: write` to push to
`gh-pages`.

**Caller contract**:

- A justfile with the `lint-sass`, `lint-md` and `lint-spellcheck` recipes.
- A Zola site in `build-dir`, built in `<build-dir>/public`.
- GitHub Pages published from the `gh-pages` branch.

```yaml
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: write

jobs:
  docs:
    uses: PeopleForBikes/.github/.github/workflows/docs-zola.yml@main
```

## lambda-deploy-rust

Builds every lambda of `working-directory` with `cargo lambda build --release
--locked`, then deploys the lambdas named in `lambdas`. The AWS credentials are
requested only once the build succeeded. Every lambda is deployed even when
another one fails, and the job fails at the end if any did.

| Input                  | Default   | Description                                                                             |
| :--------------------- | :-------- | :-------------------------------------------------------------------------------------- |
| `stage`                | required  | Deployment target (e.g. `staging`, `production`)                                        |
| `lambdas`              | required  | Names of the lambdas to deploy, separated by spaces                                     |
| `aws-region`           | required  | AWS region to deploy to                                                                 |
| `working-directory`    | `lambdas` | Path of the crate containing the lambdas                                                |
| `version-package`      | `""`      | Workspace package whose version must match the tag being deployed. No check when empty. |
| `cargo-lambda-version` | `1.9.2`   | Version of cargo lambda                                                                 |
| `use-cache`            | `true`    | Cache the dependencies between the builds                                               |

| Secret        | Description                                                   |
| :------------ | :------------------------------------------------------------ |
| `github-role` | Required. ARN of the AWS role assumed through OIDC to deploy. |
| `lambda-role` | Required. ARN of the execution role of the lambdas.           |

**Permissions**: `id-token: write` and `contents: read`.

**Caller contract**:

- A committed `Cargo.lock`, since the build is `--locked`.
- With `version-package`, the caller runs on a tag named exactly as the version
  of that package, e.g. `1.2.0`.
- `stage` selects the concurrency group: deployments to the same stage run one
  at a time, and deployments to different stages never block each other. Do not
  add a concurrency group shared by several stages to the calling job: their
  deployments would cancel each other.
- The region is an input rather than a secret because a caller cannot use a
  secret in `with`.

```yaml
on:
  push:
    tags: ["*"]

permissions:
  contents: read
  id-token: write

jobs:
  deploy:
    uses: PeopleForBikes/.github/.github/workflows/lambda-deploy-rust.yml@main
    with:
      stage: production
      lambdas: my-lambda my-other-lambda
      aws-region: us-west-2
      version-package: my-lambdas
    secrets:
      github-role: ${{ secrets.AWS_GITHUB_ROLE_ARN }}
      lambda-role: ${{ secrets.AWS_LAMBDA_ROLE_ARN }}
```

## lint-docs

Runs `just lint-md` and `just lint-spellcheck`. The workflow has no inputs.

**Permissions**: `contents: read`.

**Caller contract**: a justfile with the `lint-md` and `lint-spellcheck`
recipes.

```yaml
permissions:
  contents: read

jobs:
  docs:
    uses: PeopleForBikes/.github/.github/workflows/lint-docs.yml@main
```

## release-python-uv

Runs three jobs, one after the other:

- `build`: the checks of [ci-python-uv](#ci-python-uv)'s `lint` job, without a
  dependency cache. `just docs` builds the docs, uploaded from
  `docs/build/html/`.
- `docs`: publishes the docs to GitHub Pages, in the `gh-pages` branch.
- `release`: publishes the GitHub release of the tag, with the latest entry of
  the changelog as its body.

The workflow has no inputs.

**Permissions**: `contents: write`, for the `docs` and `release` jobs.

**Caller contract**:

- Everything [ci-python-uv](#ci-python-uv) needs, except the `test` recipe.
- `just docs` writes the HTML docs to `docs/build/html/`.
- A `CHANGELOG.md` at the root of the repository, in the [Keep a Changelog]
  format: its latest entry becomes the body of the release.
- The caller runs on a tag: the release is created for it.

```yaml
on:
  push:
    tags: ["*"]

permissions:
  contents: write

jobs:
  release:
    uses: PeopleForBikes/.github/.github/workflows/release-python-uv.yml@main
```

## release-python

The Poetry variant of [release-python-uv](#release-python-uv): the same jobs,
with Python 3.13 and the dependencies installed with `poetry install`, without a
dependency cache. The workflow has no inputs.

**Permissions**: `contents: write`, for the `docs` and `release` jobs.

**Caller contract**: everything [ci-python](#ci-python) needs, except the
`test` recipe, and the docs and changelog of
[release-python-uv](#release-python-uv).

```yaml
on:
  push:
    tags: ["*"]

permissions:
  contents: write

jobs:
  release:
    uses: PeopleForBikes/.github/.github/workflows/release-python.yml@main
```

[docker/metadata-action]: https://github.com/docker/metadata-action#tags-input
[keep a changelog]: https://keepachangelog.com
[reusable workflows]: https://docs.github.com/en/actions/sharing-automations/reusing-workflows
[zola]: https://www.getzola.org
