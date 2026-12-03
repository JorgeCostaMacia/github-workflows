# Changelog

Every released version, newest first. Each entry starts with what a repository that calls these workflows has to do, when there is something, then lists every change.

## 3.0.0

This repository starts a new history at 3.0.0, and the tags `v1` and `v2` are gone. Every caller pins `@v3`: change `@v1` or `@v2` to `@v3` in each `uses:` of this repository. A repository that still has `develop` gets the pull request checks for `main` only: `github-pull-request` no longer checks the source branch.
