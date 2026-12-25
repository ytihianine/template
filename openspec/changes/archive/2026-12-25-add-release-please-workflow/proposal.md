# Proposal

## Why

Projects created from this template have no release process: versions, changelogs, tags and GitHub Releases would each have to be set up or maintained by hand. Shipping a release-please workflow in the template gives every new project automated, reviewable releases from its first feature commit.

## What Changes

- Add a GitHub Actions workflow that runs release-please on every push to `main`, and on manual dispatch.
- Add a release-please configuration and an empty version manifest, set up for a single language-agnostic package at the repository root, with a first release of `0.1.0`.
- Add a `version.txt` file that release-please keeps in sync with the released version.
- Skip the release job in repositories marked as GitHub templates, so this repository's own versions and changelog never leak into projects created from it.
- Add `docs/releasing.md`, covering the required repository settings, the commit convention, the optional token and how to switch to a language-specific release type.

Out of scope: publishing packages or images, enforcing Conventional Commits in CI, monorepo setups, pre-release channels and maintenance branches.

## Capabilities

### New Capabilities
- `release-automation`: how a project created from the template turns merged commits into a proposed release, then into a version, changelog, tag and GitHub Release.

### Modified Capabilities

None.

## Impact

- **New files**: `.github/workflows/release-please.yml`, `release-please-config.json`, `.release-please-manifest.json`, `version.txt`, `docs/releasing.md`. No existing file changes.
- **New dependency**: the third-party action `googleapis/release-please-action`, which gets write access to contents, issues and pull requests.
- **Repository settings**: this repository must be marked as a template. Each derived project must allow GitHub Actions to create pull requests. Neither can be set from committed files.
- **Contributors**: commits that reach `main` need to follow Conventional Commits to appear in a release.
