<p align="center">
  <img src="https://raw.githubusercontent.com/JorgeCostaMacia/github-workflows/main/assets/social-preview.png" width="100%" alt="github-workflows" />
</p>

# github-workflows

> Reusable GitHub Actions workflows for the `JorgeCostaMacia.*` .NET libraries and the agent repositories — build, format check, test, pack, pull request checks and GitHub Releases — written once and called with `uses:`.

[![License](https://img.shields.io/github/license/JorgeCostaMacia/github-workflows.svg)](LICENSE.txt)
[![Release](https://github.com/JorgeCostaMacia/github-workflows/actions/workflows/release.yml/badge.svg)](https://github.com/JorgeCostaMacia/github-workflows/actions/workflows/release.yml)

Called by [ddd-dotnet](https://github.com/JorgeCostaMacia/ddd-dotnet), [quartz-dotnet](https://github.com/JorgeCostaMacia/quartz-dotnet), [serilog-dotnet](https://github.com/JorgeCostaMacia/serilog-dotnet), [bus-dotnet](https://github.com/JorgeCostaMacia/bus-dotnet), [bus-kafka-dotnet](https://github.com/JorgeCostaMacia/bus-kafka-dotnet), [bus-rabbitmq-dotnet](https://github.com/JorgeCostaMacia/bus-rabbitmq-dotnet) and [http-dotnet](https://github.com/JorgeCostaMacia/http-dotnet), and by [agent-harness](https://github.com/JorgeCostaMacia/agent-harness), [code-harness](https://github.com/JorgeCostaMacia/code-harness), [agent-settings](https://github.com/JorgeCostaMacia/agent-settings) and the private `agent-backlog`. It is public so that the public ones among them can call it. It is built for them, and nothing here is supported for anyone else.

## Workflows

| Workflow | What it does |
| --- | --- |
| [claude-plugin-validate](.github/workflows/claude-plugin-validate.yml) | `claude plugin validate .` of a Claude Code marketplace and its plugins, with the Claude Code CLI pinned in this repository |
| [dotnet-build-nuget](.github/workflows/dotnet-build-nuget.yml) | Convention guards, restore, build, format check, test and pack of a library repo, as the `nuget` artifact |
| [github-pull-request](.github/workflows/github-pull-request.yml) | The checks of every pull request in a repository that follows `git-workflow`: a Conventional Commit title |
| [github-release](.github/workflows/github-release.yml) | The GitHub Release of the pushed `vX.Y.Z` tag, its notes the tag's section of the CHANGELOG (GitHub's generated notes when there is none), for the repositories that do not release with release-please yet |
| [github-release-please](.github/workflows/github-release-please.yml) | The release with release-please: the release pull request with the version bump and the CHANGELOG entry, then the tag and the GitHub Release when it merges, with outputs for the caller's publish |

Each workflow documents itself: its header says what it does, how to call it and what the calling repo needs. `pull-request.yml` and `release.yml` are not among them: they are this repository's own, and call `github-pull-request` and `github-release-please` from the same commit.

## Calling them

> [!NOTE]
> The SHAs that pin the actions in these examples are examples. Dependabot does not update this README: when you copy an example, pin the current release of each action.

The **Develop**, **Main** and **Release** examples below serve the library repositories that do not release with release-please yet: they still have `develop`. Such a library keeps these three small workflows. A library that supports several .NET versions passes their SDKs in `dotnet-version`. **Develop** is the gate:

```yaml
name: Develop

on:
  push:
    branches: [ "develop" ]
  pull_request:
    branches: [ "develop", "main" ]

permissions:
  contents: read

concurrency:
  group: develop-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build:
    uses: JorgeCostaMacia/github-workflows/.github/workflows/dotnet-build-nuget.yml@v3
    with:
      solution: my-library.slnx
      # Both targets build and test: the net10.0 tests need the .NET 10 runtime, which its SDK brings.
      dotnet-version: |
        10.0.x
        11.0.x
```

**Main** builds the same way and pushes the packages to nuget.org. The push is the caller's own job, because the Trusted Publishing policy on nuget.org names the repo's `main.yml` and its `nuget` environment. That environment accepts only `main`, and each publish shows under Deployments:

```yaml
name: Main

on:
  push:
    branches: [ "main" ]

permissions:
  contents: read

concurrency:
  group: main

jobs:
  build:
    uses: JorgeCostaMacia/github-workflows/.github/workflows/dotnet-build-nuget.yml@v3
    with:
      solution: my-library.slnx
      # Both targets build and test: the net10.0 tests need the .NET 10 runtime, which its SDK brings.
      dotnet-version: |
        10.0.x
        11.0.x

  publish:
    needs: build
    runs-on: ubuntu-latest
    timeout-minutes: 10
    environment:
      name: nuget
      url: https://www.nuget.org/profiles/JorgeCostaMacia
    permissions:
      id-token: write # the OIDC token that nuget.org exchanges for a one-hour API key
    steps:
      - name: Download nuget artifact
        uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2
        with:
          name: nuget
          path: nuget
      - name: NuGet login
        uses: NuGet/login@8d196754b4036150537f80ac539e15c2f1028841 # v1.2.0
        id: login
        with:
          user: JorgeCostaMacia
      # One push for every package (the shell expands the list; each .snupkg goes with its .nupkg).
      # --skip-duplicate: a version already on nuget.org is left as it is, so a push to main that did not move the
      # version publishes nothing.
      - name: Push NuGet
        env:
          NUGET_API_KEY: ${{ steps.login.outputs.NUGET_API_KEY }}
        run: dotnet nuget push nuget/*.nupkg --api-key "$NUGET_API_KEY" --source https://api.nuget.org/v3/index.json --skip-duplicate
```

**Release** calls `github-release`, which creates the GitHub Release of each `vX.Y.Z` tag that the GitFlow finish pushes. Its notes are the tag's section of the library's `CHANGELOG.md` (`## 1.2.0`, one paragraph per line). A repository that releases with release-please does not use it (below).

```yaml
name: Release

on:
  push:
    tags:
      - 'v*.*.*'

permissions:
  contents: write

jobs:
  release:
    uses: JorgeCostaMacia/github-workflows/.github/workflows/github-release.yml@v3
```

A repository that follows `git-workflow` (pull requests into `main`) checks each of them with **Pull request**. GitHub names the check `git-workflow / Title`, after the caller's job: that is the name that the ruleset of `main` requires. A repository that still has `develop` can call it too, for its pull requests to `main`: it checks only the title, not the source branch.

```yaml
name: Pull request

on:
  pull_request:
    branches: [main, 'release/*.x']
    types: [opened, edited, reopened, synchronize]

permissions:
  contents: read

concurrency:
  group: pull-request-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  git-workflow:
    uses: JorgeCostaMacia/github-workflows/.github/workflows/github-pull-request.yml@v3
```

A Claude Code marketplace adds a `claude-plugin` job to the same workflow, and its ruleset requires `claude-plugin / Validate`. The marketplace needs no `package.json`: the Claude Code CLI is pinned here, in the lockfile of the [claude-plugin-validate action](.github/actions/claude-plugin-validate). Locally, run `claude plugin validate .` with the Claude Code that you have installed.

```yaml
  claude-plugin:
    uses: JorgeCostaMacia/github-workflows/.github/workflows/claude-plugin-validate.yml@v3
```

A repository that releases with release-please replaces its **Release** on tags with one on pushes to `main`. Its next jobs build and publish, or deploy, only when the run created a release. The [workflow's header](.github/workflows/github-release-please.yml) lists the settings and the `release-please-config.json` that it needs.

```yaml
name: Release

on:
  push:
    branches: [main, 'release/*.x']

permissions:
  contents: write
  pull-requests: write
  issues: write

concurrency:
  group: release-${{ github.ref }}

jobs:
  release-please:
    uses: JorgeCostaMacia/github-workflows/.github/workflows/github-release-please.yml@v3
```

## Trying a change

There is nothing to build here: a workflow only really runs when a repository calls it. Before a change merges, a caller's branch pins this repository's branch of the change (`@<name>-<YYYYMMDDHHmm>`) instead of the major tag, and its own workflows run it.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow, the release and how to try a change before it, and [AGENTS.md](AGENTS.md) for how the repository is put together.

## Versioning

Every release is a `vX.Y.Z` tag with its GitHub Release, which release-please creates. After each release, the owner moves the major tag, `v3`, which callers pin (`@v3`): a compatible change reaches them with no change on their side, and a breaking one gets a new major. What a version asks of the repositories that call it is in [CHANGELOG.md](CHANGELOG.md).

## Contact

- [LinkedIn](https://www.linkedin.com/in/jorge-costa-macia-842817164/)
- [GitHub](https://github.com/JorgeCostaMacia/)
- [Bitbucket](https://bitbucket.org/jorgecostamacia/)
