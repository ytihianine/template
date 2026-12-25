# Proposal

## Why

Releases are computed from the commits on `main`, and commits that do not follow Conventional Commits are left out of the changelog without any warning. With squash merging, the pull request title becomes that commit, yet nothing checks it before the merge, when it is still easy to fix.

## What Changes

- Add a GitHub Actions workflow that checks the title of every pull request against Conventional Commits, and checks it again when the title is edited or new commits are pushed.
- Accept the usual types (`feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`), with an optional free-form scope and an optional `!`.
- Document the check in `docs/releasing.md`: accepted titles, how to make the check mandatory, how it interacts with release pull requests, and how to customize it.
- List the new workflow in `readme.md`.

Out of scope: checking individual commit messages, local Git hooks, commenting on pull requests, rewriting titles, and changing repository settings such as branch protection or merge methods.

## Capabilities

### New Capabilities
- `pull-request-title-check`: which pull request titles are accepted, when they are checked, and what contributors see when a title is rejected.

### Modified Capabilities

None. `release-automation` keeps the same requirements; its guide only gains a section.

## Impact

- **New file**: `.github/workflows/pr-title.yml`.
- **Changed files**: `docs/releasing.md`, `readme.md`.
- **New dependency**: the third-party action `amannn/action-semantic-pull-request`, with read-only access to pull requests.
- **Contributors**: pull requests with a non-conventional title show a failed check. It blocks merging only in projects that make the check required.
- **Bots**: tools that open pull requests must use conventional titles. Release pull requests, titled `chore(main): release <version>`, already do.
