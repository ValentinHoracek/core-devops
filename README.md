# core-devops

Reusable CI/CD pipeline templates, so a new project gets its checks without copying pipeline code.
They are GitHub Actions [reusable workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows): a project calls them with a few lines.

Part of [core](https://github.com/ValentinHoracek/core).

## Templates

| Workflow | What it does | Inputs (default) |
|---|---|---|
| `dotnet-ci.yml` | Restores, builds and tests a .NET solution. Can also pack it | `solution` (required), `dotnet-version` (`10.0.x`), `pack` (`false`) |
| `workflow-lint.yml` | Checks the workflows with actionlint, and that container images are pinned by digest | `image-paths` (`.github scripts`), `allow-variable-digests` (`false`) |
| `checkov.yml` | Looks for insecure settings | `frameworks` (`github_actions`), `directory` (`.`) |
| `kubernetes-manifests.yml` | Builds each app with Kustomize and checks it against the Kubernetes schemas | `apps-directory` (`apps`), `argocd-directory` (`argocd`) |

No template needs secrets or more than read access.

## Example

`.github/workflows/checks.yml` in a .NET project:

```yaml
name: Checks

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  dotnet:
    name: .NET
    uses: ValentinHoracek/core-devops/.github/workflows/dotnet-ci.yml@main
    with:
      solution: Core.slnx

  workflow-lint:
    name: Lint
    uses: ValentinHoracek/core-devops/.github/workflows/workflow-lint.yml@main
```

`@main` always takes the newest template. To control updates, use a commit SHA instead.

In a ruleset, the name of a required check has both job names, for example `.NET / Build and test`.

## Tests

`checks.yml` runs every template on each pull request, on this repository or on a small sample in `tests/`.

> **Status:** checks only. Deployment is not a template yet: it is still in [DevOps](https://github.com/ValentinHoracek/DevOps) and [GitOps](https://github.com/ValentinHoracek/GitOps).
