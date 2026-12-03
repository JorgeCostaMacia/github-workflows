# Contributing

This repository follows the `git-workflow` skill of [agent-harness](https://github.com/JorgeCostaMacia/agent-harness): every change lands on `main` through a `feature/` or `bugfix/` pull request, squashed. A version is a `release/X.Y.Z` pull request to `main`, then the tag `vX.Y.Z` on its squash commit. The one step of its own is moving the major tag, below.

Remote is always `origin`.

## Versions

There is no version file: the version is the tag.

- **`vX.Y.Z`** is the release: annotated, on the squash commit of its release pull request on `main`. Pushing it creates its GitHub Release (`release.yml`). It never moves: a mistake is fixed with the next version.
- **`vX`**, the major tag, is the one callers pin (`@v3`). Every release moves it to the commit of its `vX.Y.Z`; it is the only tag that is ever moved, and the only push that needs `--force`.

A release is a minor or a patch when every caller keeps working (a fix, a new optional input, a comment), and a new major when one would break (a renamed or removed workflow, input or output, a new required input). A new major gets its own major tag, and the previous one stays where it was until every repo has moved off it.

## Changelog

[CHANGELOG.md](CHANGELOG.md) has an entry for every version (the `changelog` skill): what a calling repository has to do, when there is something, then every change. It is written in the `release/X.Y.Z` pull request, one paragraph per line; the tag's Release takes that section as its notes.

## Releasing

The first two steps are the `git-workflow` release. The person merges the pull request and pushes the tags.

```bash
# 1. Prepare: from main, with the work merged and tried from a caller (below)
git switch main && git pull --ff-only && git switch -c release/1.2.0
# write the CHANGELOG.md entry and commit it
git push -u origin release/1.2.0
gh pr create --base main --title "chore(release): prepare v1.2.0"   # squash

# 2. Tag the squash commit on main
git switch main && git pull --ff-only
git tag -a v1.2.0 <squash-commit> --cleanup=verbatim -m "Release v1.2.0"
git push origin v1.2.0

# 3. Move the major tag to the release, pointing at its commit (not at the v1.2.0 tag)
git tag -fa v1 -m "v1" "v1.2.0^{}"
git push origin v1 --force
```

Moving `v1` is the only force push, and the `protect-version-tags` ruleset lets only the repository admin do it.

## Trying a change before releasing it

There is nothing to build here: a workflow only really runs when a repository calls it, on the real runner with the real secrets. So **every change is tried from a caller before its pull request merges**: a caller's branch points at this repository's branch instead of the major tag (`uses: …/dotnet-build-nuget.yml@feature/<name>`), and its workflows run it. A library tries `dotnet-build-nuget` (in Develop, and in Main for what only Main runs). A Claude Code marketplace tries `claude-plugin-validate`, and any repository that follows `git-workflow` tries `github-pull-request`, in a draft pull request. This repository's own pull requests run `github-pull-request`, and its tags run `github-release`. The pin goes back to the major tag before that branch is merged.
