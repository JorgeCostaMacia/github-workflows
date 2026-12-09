# Changelog

Every released version, newest first. Each entry starts with what a repository that calls these workflows has to do, when there is something, then lists every change that reaches them. Changes to the docs, CI, tests or build alone are not listed.

## [4.2.2](https://github.com/JorgeCostaMacia/github-workflows/compare/v4.2.1...v4.2.2) (2026-12-09)


### Fixed

* close the gaps that the full review found in the pull request check and the NuGet build ([#16](https://github.com/JorgeCostaMacia/github-workflows/issues/16)) ([7a2f422](https://github.com/JorgeCostaMacia/github-workflows/commit/7a2f422f101f96d7005881e009b4a9dfdce56430))

## [4.2.1](https://github.com/JorgeCostaMacia/github-workflows/compare/v4.2.0...v4.2.1) (2026-12-08)


### Fixed

* refuse an override marker inside a line, and run the title check with no concurrency ([#14](https://github.com/JorgeCostaMacia/github-workflows/issues/14)) ([6dac8ff](https://github.com/JorgeCostaMacia/github-workflows/commit/6dac8ff264e034b2203f41080630265522d20935))

## [4.2.0](https://github.com/JorgeCostaMacia/github-workflows/compare/v4.1.0...v4.2.0) (2026-12-08)


### Added

* check that a breaking change is in the title and in the description, and build nothing on an edit ([75ea752](https://github.com/JorgeCostaMacia/github-workflows/commit/75ea752df123e37aa18ec9b1587f31f5984c90f4))


### Fixed

* refuse a breaking change mention inside a line of the description ([a35e95b](https://github.com/JorgeCostaMacia/github-workflows/commit/a35e95b71ecf1ab3ed1431e22341c052e2037360))

## [4.1.0](https://github.com/JorgeCostaMacia/github-workflows/compare/v4.0.0...v4.1.0) (2026-12-08)


### Added

* take the release token of a GitHub App, and build the commit of the release ([#8](https://github.com/JorgeCostaMacia/github-workflows/issues/8)) ([003ffcc](https://github.com/JorgeCostaMacia/github-workflows/commit/003ffcc8a5b1c661fe1170018788bcf039103666))


### Fixed

* pass the environment's key to github-release-please with secrets: inherit ([#9](https://github.com/JorgeCostaMacia/github-workflows/issues/9)) ([e703b60](https://github.com/JorgeCostaMacia/github-workflows/commit/e703b601fbe2af9e45c54b3900c1f1c34e9e9a0e))

## [4.0.0](https://github.com/JorgeCostaMacia/github-workflows/compare/v3.1.0...v4.0.0) (2026-12-03)


### ⚠ BREAKING CHANGES

* `github-release` is removed. A repository that released on its tags calls `github-release-please` on pushes to `main` instead (see the README). Callers move from `@v3` to `@v4`.

### Added

* build the -dev prerelease of a library, and drop github-release ([#6](https://github.com/JorgeCostaMacia/github-workflows/issues/6)) ([817568e](https://github.com/JorgeCostaMacia/github-workflows/commit/817568eff383bf60a58a6a955ec460121f775071))

## [3.1.0](https://github.com/JorgeCostaMacia/github-workflows/compare/v3.0.0...v3.1.0) (2026-12-03)


### Added

* release with release-please, and bring the docs in step with v3 ([#1](https://github.com/JorgeCostaMacia/github-workflows/issues/1)) ([972d163](https://github.com/JorgeCostaMacia/github-workflows/commit/972d163004a6d0ff12fb78de6732e6fc1cca0fb2))

## 3.0.0

This repository starts a new history at 3.0.0, and the tags `v1` and `v2` are gone. Every caller pins `@v3`: change `@v1` or `@v2` to `@v3` in each `uses:` of this repository. A repository that still has `develop` gets the pull request checks for `main` only: `github-pull-request` no longer checks the source branch.

### Added

- `claude-plugin-validate`: `claude plugin validate .` of a Claude Code marketplace and its plugins, with the Claude Code CLI pinned in this repository.
- `dotnet-build-nuget`: convention guards, restore, build, format check, test and pack of a .NET library repository, as the `nuget` artifact.
- `github-pull-request`: the check of every pull request in a repository that follows `git-workflow`, a Conventional Commit title (`Title`).
- `github-release`: the GitHub Release of the pushed `vX.Y.Z` tag, its notes the tag's section of the caller's `CHANGELOG.md`.
- `github-release-please`: the release with release-please, the release pull request, then the tag and the GitHub Release when it merges, with outputs for the caller's publish.

### Removed

- The `Source branch` check of `github-pull-request`: it no longer checks that a pull request to `main` comes from `develop` or `hotfix/*`.
