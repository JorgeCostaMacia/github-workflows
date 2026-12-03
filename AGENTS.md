# github-workflows — working in this repo

The **reusable GitHub Actions workflows** that the `JorgeCostaMacia.*` .NET library repos call from their own Develop, Main and Release, and that the agent repos (agent-harness, code-harness, agent-settings and others) call from their own Pull request and Release. Nothing runs here on its own: every workflow is `on: workflow_call`, and it runs in the caller's context, with the caller's permissions and token.

## What belongs here

A workflow that more than one of those repos repeats, and that only differs between them by what can be an input. What is particular to one repo stays in that repo's own workflow.

## Layout

All in `.github/workflows/`, flat, since GitHub does not allow reusable workflows in subfolders. Names read `<stack>-<action>-<variant>`, so each family sorts together:

- `claude-plugin-validate` — `claude plugin validate .` of a Claude Code marketplace, with the Claude Code CLI pinned here.
- `dotnet-build-nuget` — convention guards, restore, build, format check, test and pack of a library repo, as the `nuget` artifact.
- `github-pull-request` — the checks that `git-workflow` asks of every pull request: a Conventional Commit title (**Title**).
- `github-release` — the GitHub Release of the pushed `vX.Y.Z` tag, with `gh`: its notes are the tag's section of the caller's `CHANGELOG.md`, or GitHub's generated notes when there is none. Nothing attached.
- `github-release-please` — the release with `googleapis/release-please-action`: on each push to `main`, the release pull request; when it merges, the tag, the GitHub Release and the outputs that the caller's publish or deploy jobs read.

Two files beside them are this repository's own, not `workflow_call`:

- `pull-request.yml` — the checks of every pull request to `main` and to `release/<major>.x`, by calling `github-pull-request` from the same commit.
- `release.yml` — the release of this repository, by calling `github-release-please` from the same commit on each push to `main`: the release pull request, then the tag `vX.Y.Z` and its GitHub Release when the person merges it. It never touches the major tag.

`release-please-config.json` and `.release-please-manifest.json`, at the root, are the configuration of release-please and the last released version. `.github/CODEOWNERS` names the owner, whose review the ruleset of `main` requires.

`.github/actions/` holds the composite actions that a reusable workflow runs with `uses: $/.github/actions/<name>`. `$/` is this repository at the commit that runs, so an action, and the files next to it, always match the workflow that calls it. `claude-plugin-validate` keeps there the `package.json`, `pnpm-lock.yaml` and `pnpm-workspace.yaml` that pin the Claude Code CLI. `.github/dependabot.yml` proposes the updates of the pinned actions and of that lockfile. `.claude/settings.json` holds the agent's permission rules.

`assets/` holds the icon and the social preview; `social-preview.png` is rendered from `social-preview.svg`, and is what the README shows and what is uploaded as the repo's social preview.

## The design, and why

- **The push to nuget.org stays in the caller.** The Trusted Publishing policy on nuget.org names the repository and its workflow file, and the docs say nothing about a login made inside a reusable workflow. The caller's `main.yml` keeps `NuGet/login` and the push (it downloads the `nuget` artifact), so the policy names `main.yml` as before, and a workflow of this repo never gets `id-token: write`: whoever moves a tag here cannot mint a publishing key.
- **nuget.org only.** The libraries consume nothing private, so there is no feed credential to pass.
- **Self-documented.** Each workflow's header says what it does, how to call it and what the calling repo needs, and each step explains what the code does not say. No separate docs.
- **Inputs are not re-validated.** A wrong solution name fails on its own, with a clear enough error.
- **Only trusted actions.** An action comes from GitHub (`actions/*`, `github/*`) or from the vendor of a tool that the repos already use (`pnpm/*`, `NuGet/*`, `googleapis/release-please-action`). An independent tool adds one more party to trust, even when it is pinned, so it needs the person's decision. The agent repositories and this one allow only those actions (the repository setting "allowed actions: selected") and require every action pinned by its full SHA (reusable workflows called by their major tag are exempt), so a workflow that uses a new action fails in each of them until the person adds it to that list.

## Versioning

The version is the tag. release-please creates each `vX.Y.Z` tag, which never moves. Callers pin the major tag (`@v3`), which the owner moves to the new `vX.Y.Z` commit after every release. The titles of the merged pull requests set the version: a breaking change is a major, a `feat` a minor, and a `fix`, `perf` or `revert` a patch; the other types make no release. An update of a pinned action or of the CLI reaches every caller, so it is a `fix(deps)`. Renaming or removing a workflow, input or output, or adding a required input, is a breaking change: its title has `!`, and the `BREAKING CHANGE:` paragraph of its description says what a caller has to do. release-please writes that paragraph and the title of each pull request into [CHANGELOG.md](CHANGELOG.md), in the release pull request. The steps are in [CONTRIBUTING.md](CONTRIBUTING.md).

The `protect-version-tags` ruleset covers `v*`: it blocks updates, deletions and force pushes, with the repository admin as the only bypass, which is what lets the owner move the major tag. It allows creations, because the run's token of `release.yml` creates each `vX.Y.Z` tag.

## CI

`pull-request.yml` checks every pull request to `main` and to `release/<major>.x` with `github-pull-request` from the same commit, so a change to it is checked on its own pull request. The ruleset of `main` requires `git-workflow / Title` and the review of the code owner. `release.yml` runs `github-release-please` from the same commit on each push to `main`. CodeQL (the repository's default setup, with the `actions` language) checks the workflows on every pull request and push. There is nothing to build. A workflow is only truly tried when a caller runs it, so before its pull request merges, a caller's branch pins the branch of the change and runs it (CONTRIBUTING.md).

Before a pull request: `git diff --check`, and every workflow line at most 120 columns (except the commands and error messages that read better whole).

## Style, Git

- Workflows, comments and docs in English. LF line endings (`.gitattributes`, `.editorconfig`).
- Workflows up to 120 columns, except a command or an error message that reads better whole. Markdown follows the `markdown` skill: one paragraph per line, never wrapped by hand.
- Secrets and inputs reach scripts as environment variables, never pasted into the script.
- Every workflow states its `permissions`, and a job that needs more than read states only what it needs. Every job has a `timeout-minutes`. Every checkout has `persist-credentials: false`: a step that needs the token takes it from `env`.
- Workflows from a fork run only after the person reads the pull request and approves the run (`all_external_contributors`). An agent never approves a run from a fork.
- Third-party actions pinned by the full commit SHA, with the version as a comment (`actions/checkout@<sha> # v7.0.1`): a tag can be moved by whoever controls the action's repository, a SHA cannot. Pick a release at least 3 days old, like the pnpm and NuGet installs. Dependabot (`.github/dependabot.yml`) proposes the updates, with a 3-day cooldown, as pull requests to `main`. This repository's own workflows are the exception: callers pin them by the major tag (`@v3`), which the `protect-version-tags` ruleset protects. Never an action that downloads code at run time. What `gh`, already on the runner, does in a line (a Release) takes no third-party action.
- Workflow: the `git-workflow` skill of [agent-harness](https://github.com/JorgeCostaMacia/agent-harness), like the other agent repos, for every branch, pull request, release and tag. Every change enters `main` through a squashed pull request from a `<name>-<YYYYMMDDHHmm>` branch. release-please creates each `vX.Y.Z` tag when the person merges its release pull request. The one step that is particular to this repository is the move of the major tag after each release, which the owner does by hand (CONTRIBUTING.md). An agent never creates, moves or deletes a tag.
- Commits with the repo's own identity (`git config --local`), the personal one, in the format of the `git-commit` skill.
- Permissions: `.claude/settings.json` is a copy of [agent-settings](https://github.com/JorgeCostaMacia/agent-settings). It asks before a push, so the agent does every local step and gives the person the push command.

## Relevant skills

They are in [agent-harness](https://github.com/JorgeCostaMacia/agent-harness).

- `git-workflow`: branches, pull requests, releases and tags.
- `git-commit` and `create-pull-request`: commit messages and pull request bodies.
- `changelog`: the entry of every release, which release-please writes, and its groups (the Release takes it as its notes).
- `markdown`: how every `.md` here is written.
- `simplified-technical-english`: every English text.
