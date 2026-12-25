# Tasks

## 1. Release configuration

- [x] 1.1 Create `release-please-config.json` with the published `$schema` reference and a root package `.` using the four keys in design.md; verify it validates against release-please's `schemas/config.json`
- [x] 1.2 Create `.release-please-manifest.json` containing `{}` and `version.txt` containing `0.0.0`; verify the manifest parses as JSON and both files are tracked by Git

## 2. Workflow

- [x] 2.1 Create `.github/workflows/release-please.yml` with the triggers, template condition, permissions, concurrency group, token fallback and pinned action from design.md; verify `actionlint` reports no errors (for example with the `rhysd/actionlint` Docker image)
- [x] 2.2 Verify that the pinned commit matches the `v5.0.4` tag with `git ls-remote --tags https://github.com/googleapis/release-please-action.git v5.0.4`

## 3. Release guide

- [x] 3.1 Write the setup part of `docs/releasing.md`: allowing GitHub Actions to create pull requests, the optional `RELEASE_PLEASE_TOKEN` secret and when it is needed, the `main` trigger, and manual re-runs; verify every file, secret and setting name matches the workflow
- [x] 3.2 Write the usage part: which commit types produce which version bump, squash-merge titles, and how to publish a release by merging the pull request; verify the examples agree with the scenarios in `specs/release-automation/spec.md`
- [x] 3.3 Write the adaptation part: switching `release-type` (including removing `version.txt` when it is unused), setting the current version in an existing project, where to add a publish job, and why the job is skipped in template repositories; verify a changed example config still validates against the schema from 1.1

## 4. Integration check

- [ ] 4.1 With the user's agreement to push a temporary branch, add a `feat:` commit on top of this change and run `npx release-please release-pr --dry-run --repo-url=ytihianine/template --target-branch=<branch>` with a GitHub token; verify it proposes `0.1.0` with updates to `CHANGELOG.md`, `version.txt` and the manifest, then delete the branch
- [x] 4.2 Ask the user to mark the repository as a template; verify `is_template` is `true` in the GitHub API response for the repository

## Workflow follow-up

- After merging, confirm that the workflow run on `main` shows the release job as skipped.
- Create a project from the template, follow `docs/releasing.md`, push a `feat:` commit and merge the release pull request; confirm that tag `v0.1.0` and its GitHub Release exist.
