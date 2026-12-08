# Contributing

This repository follows the `git-workflow` skill of [agent-harness](https://github.com/JorgeCostaMacia/agent-harness): every change lands on `main` through a pull request from a short branch, `<name>-<YYYYMMDDHHmm>`, squashed. [release-please](https://github.com/googleapis/release-please) keeps the release pull request open, and its merge creates the tag `vX.Y.Z` and its GitHub Release. The one step of its own is moving the major tag, below.

Remote is always `origin`.

## Versions

The version is the tag. `.release-please-manifest.json` holds the last released version, and `release-please-config.json` holds the configuration of release-please.

- **`vX.Y.Z`** is the release. release-please creates it with its GitHub Release (`release.yml`) when the person merges the release pull request. It never moves: a mistake is fixed with the next version.
- **`vX`**, the major tag, is the one callers pin (`@v4`). After every release, the owner moves it to the commit of the new `vX.Y.Z`. It is the only tag that ever moves, and the only push that needs `--force`.

The title of each merged pull request (a Conventional Commit) sets how the version grows: a breaking change (`!`) is a major, a `feat` a minor, and a `fix`, `perf` or `revert` a patch. The other types (`docs`, `ci`, `chore`…) make no release. A change that renames or removes a workflow, an input or an output, or that adds a required input, is a breaking change. Its title has `!`, and its description ends with the `BREAKING CHANGE:` paragraph: what a caller has to do. A new major gets its own major tag, and the previous one stays where it was until every repository has moved off it.

## Changelog

[CHANGELOG.md](CHANGELOG.md) has an entry for every version. release-please writes it in the release pull request: one line for each merged pull request, its title, in the groups of `release-please-config.json`. What a calling repository has to do comes from the `BREAKING CHANGE:` paragraph of each breaking pull request. The GitHub Release takes the entry as its notes.

## Releasing

The person decides when to release, by merging the release pull request, `chore(main): release X.Y.Z`. release-please opens or updates it after every merge that makes a release, and it stays open until the person wants a release. The token of the GitHub App [jorgecostamacia-release](https://github.com/JorgeCostaMacia/github-release-app) opens it (`app: true`, with the key in the `release` environment), so it runs its checks like any other pull request, and the person approves and merges it as usual. When it merges, `release.yml` creates the tag `vX.Y.Z` and its GitHub Release.

Then the owner moves the major tag by hand, to the commit of the new release (not to the `vX.Y.Z` tag). Replace `v4.X.Y` with the new version:

```bash
git fetch --tags
git tag -fa v4 -m "v4" "v4.X.Y^{}"
git push origin v4 --force
```

A new major creates its major tag instead, with no `-f` and no `--force`: `git tag -a v5 -m "v5" "v5.0.0^{}"`, then `git push origin v5`.

The `protect-version-tags` ruleset on `v*` blocks updates, deletions and force pushes, with the repository admin as the only bypass: only the admin can move `v4`. It allows creations, because the App's token in `release.yml` creates each `vX.Y.Z` tag.

## Trying a change before releasing it

There is nothing to build here: a workflow only really runs when a repository calls it, on the real runner with the real secrets. So **every change is tried from a caller before its pull request merges**: a caller's branch points at this repository's branch instead of the major tag (`uses: …/dotnet-build-nuget.yml@<name>-<YYYYMMDDHHmm>`), and its workflows run it. A library tries `dotnet-build-nuget` in its Pull request; what only its Release runs (the prerelease version and the publish) runs after the merge, so check that run. A Claude Code marketplace tries `claude-plugin-validate`, and any repository that follows `git-workflow` tries `github-pull-request`, in a draft pull request. This repository's own pull requests run `github-pull-request`, and its pushes to `main` run `github-release-please`. The pin goes back to the major tag before that branch is merged.
