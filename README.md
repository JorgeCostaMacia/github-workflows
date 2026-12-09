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
| [dotnet-build-nuget](.github/workflows/dotnet-build-nuget.yml) | Convention guards, restore, build, format check, test and pack of a library repo, as the `nuget` artifact, with the version in its files or the prerelease `X.Y.Z-dev.<run>` |
| [github-pull-request](.github/workflows/github-pull-request.yml) | The checks of every pull request in a repository that follows `git-workflow`: a Conventional Commit title, and a breaking change marked in the title and in the description |
| [github-release-please](.github/workflows/github-release-please.yml) | The release with release-please: the release pull request with the version bump and the CHANGELOG entry, then the tag and the GitHub Release when it merges, with outputs for the caller's publish |

Each workflow documents itself: its header says what it does, how to call it and what the calling repo needs. `pull-request.yml` and `release.yml` are not among them: they are this repository's own, and call `github-pull-request` and `github-release-please` from the same commit.

## Calling them

> [!NOTE]
> The SHAs that pin the actions in these examples are examples. Dependabot does not update this README: when you copy an example, pin the current release of each action.

Every caller follows `git-workflow`: pull requests into `main`, and release-please for the releases. Each repository has three small workflows, **Pull request**, **Pull request code** and **Release**.

GitHub names each check after the caller's job and the called job (`git-workflow / Title`, `build / build`, `claude-plugin / Validate`): those are the names that the ruleset of `main` requires. They do not depend on the workflow file, so a check can move from one file to another and keep its name.

**Pull request** checks the title and the description of every pull request. It runs again when the person or an agent edits them (`edited`), and it has only that check, so an edit builds nothing. It has no concurrency group: the check takes seconds, and a cancelled run of a required check blocks the merge even when a newer run passed:

```yaml
name: Pull request

on:
  pull_request:
    branches: [main, 'release/*.x']
    types: [opened, edited, reopened, synchronize]

permissions:
  contents: read

jobs:
  git-workflow:
    uses: JorgeCostaMacia/github-workflows/.github/workflows/github-pull-request.yml@v4
```

**Pull request code** checks the code, only when it changes: no `edited`, and a concurrency group of its own. Do not move its jobs into Pull request behind an `if`: a skipped job counts as a passed check, and with `cancel-in-progress` an edit would cancel the build and leave a skipped one in its place. A library has the `build` job, its gate. A library that supports several .NET versions passes their SDKs in `dotnet-version`:

```yaml
name: Pull request code

on:
  pull_request:
    branches: [main, 'release/*.x']
    types: [opened, reopened, synchronize]

permissions:
  contents: read

concurrency:
  group: pull-request-code-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  build:
    uses: JorgeCostaMacia/github-workflows/.github/workflows/dotnet-build-nuget.yml@v4
    with:
      solution: my-library.slnx
      # Both targets build and test: the net10.0 tests need the .NET 10 runtime, which its SDK brings.
      dotnet-version: |
        10.0.x
        11.0.x
```

A Claude Code marketplace has a `claude-plugin` job instead of `build`. The marketplace needs no `package.json`: the Claude Code CLI is pinned here, in the lockfile of the [claude-plugin-validate action](.github/actions/claude-plugin-validate). Locally, run `claude plugin validate .` with the Claude Code that you have installed.

```yaml
  claude-plugin:
    uses: JorgeCostaMacia/github-workflows/.github/workflows/claude-plugin-validate.yml@v4
```

**Release** runs on each push to `main`. release-please keeps the release pull request up to date, and when the person merges it, the same run creates the tag and the GitHub Release. With `app: true` and `secrets: inherit`, release-please takes the token of a GitHub App, whose Client ID and private key are in the repository's `release` environment: the release pull request then runs its checks like any other, and the person approves and merges it as usual. Without the App, the run's token opens it, so it runs no checks, and the person merges it with the bypass of the ruleset: `gh pr merge <number> --squash --admin`. The [workflow's header](.github/workflows/github-release-please.yml) lists the settings and the `release-please-config.json` that it needs. A repository that publishes nothing, such as a marketplace, has only this job:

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
    uses: JorgeCostaMacia/github-workflows/.github/workflows/github-release-please.yml@v4
    with:
      app: true
    secrets: inherit
```

A library builds and publishes in the same run, after release-please. When the run created no release, it publishes the prerelease `X.Y.Z-dev.<run>` of what was merged. When it created one (the merge of the release pull request), it publishes the stable version. The push to nuget.org is the library's own job, because the Trusted Publishing policy on nuget.org names the library's `release.yml` and its `nuget` environment. That environment accepts only `main` and `release/*.x`, and each publish shows under Deployments:

```yaml
name: Release

on:
  push:
    branches: [main, 'release/*.x']

permissions:
  contents: read

# One run at a time on each branch, never cancelled once it starts: a cancelled run could create the tag of a
# release and stop before its push to nuget.org. A run that waits is replaced by a newer one, which builds a main that
# has its changes, so after quick merges only the last one publishes its prerelease. When the replaced run was the
# merge of the release pull request, the newer run publishes that release from the commit of its tag instead, and the
# commits after it get their prerelease on the next push to main.
concurrency:
  group: release-${{ github.ref }}

jobs:
  release-please:
    uses: JorgeCostaMacia/github-workflows/.github/workflows/github-release-please.yml@v4
    # GitHub checks these against the called workflow before it runs; the job of the App uses none of them.
    permissions:
      contents: write
      pull-requests: write
      issues: write
    with:
      app: true
    secrets: inherit

  build:
    needs: release-please
    uses: JorgeCostaMacia/github-workflows/.github/workflows/dotnet-build-nuget.yml@v4
    with:
      solution: my-library.slnx
      dotnet-version: |
        10.0.x
        11.0.x
      # No release in this run: the prerelease X.Y.Z-dev.<run>. The merge of the release pull request: X.Y.Z.
      prerelease: ${{ needs.release-please.outputs.release_created != 'true' }}
      # The commit of the release, which can be older than the pushed one when this run replaced a waiting one.
      # Empty when the run created no release: then the pushed commit is built.
      ref: ${{ needs.release-please.outputs.sha }}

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
      # --skip-duplicate: a version already on nuget.org is left as it is, so a rerun publishes nothing new.
      - name: Push NuGet
        env:
          NUGET_API_KEY: ${{ steps.login.outputs.NUGET_API_KEY }}
        run: dotnet nuget push nuget/*.nupkg --api-key "$NUGET_API_KEY" --source https://api.nuget.org/v3/index.json --skip-duplicate
```

## Trying a change

There is nothing to build here: a workflow only really runs when a repository calls it. Before a change merges, a caller's branch pins this repository's branch of the change (`@<name>-<YYYYMMDDHHmm>`) instead of the major tag, and its own workflows run it.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow, the release and how to try a change before it, and [AGENTS.md](AGENTS.md) for how the repository is put together.

## Versioning

Every release is a `vX.Y.Z` tag with its GitHub Release, which release-please creates. After each release, the owner moves the major tag, `v4`, which callers pin (`@v4`): a compatible change reaches them with no change on their side, and a breaking one gets a new major. What a version asks of the repositories that call it is in [CHANGELOG.md](CHANGELOG.md).

## Contact

- [LinkedIn](https://www.linkedin.com/in/jorge-costa-macia-842817164/)
- [GitHub](https://github.com/JorgeCostaMacia/)
- [Bitbucket](https://bitbucket.org/jorgecostamacia/)
