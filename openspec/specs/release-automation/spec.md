# release-automation Specification

## Purpose

Defines how a project created from the template turns the commits merged into its main branch into reviewed, versioned releases without manual version or changelog editing.

## Requirements

### Requirement: Release pull request is proposed from merged commits
The system SHALL maintain a single open release pull request against `main` that contains the next version and the changelog entries for all releasable commits merged since the last release. Features, fixes and breaking changes, written as Conventional Commits, are releasable.

#### Scenario: First releasable commit since the last release
- **WHEN** a `feat:` or `fix:` commit is pushed to `main` and no release pull request is open
- **THEN** a release pull request is opened with the next version and a changelog entry for that commit

#### Scenario: More commits arrive before the release
- **WHEN** another releasable commit is pushed to `main` while a release pull request is open
- **THEN** the existing release pull request is updated to include it and no second one is opened

#### Scenario: Only non-releasable commits
- **WHEN** only commits such as `chore:` or `ci:`, or commits that do not follow the convention, were pushed since the last release
- **THEN** no release pull request is opened

### Requirement: Next version follows semantic versioning
The system SHALL derive the next version from the releasable commits since the last release. While the version is below `1.0.0`, a breaking change SHALL bump the minor version instead of the major version.

#### Scenario: Project has never been released
- **WHEN** the first release pull request is opened in a project with no previous release
- **THEN** it proposes version `0.1.0`

#### Scenario: Fixes only
- **WHEN** the current version is `1.2.3` and only `fix:` commits were merged since
- **THEN** the proposed version is `1.2.4`

#### Scenario: Feature
- **WHEN** the current version is `1.2.3` and at least one `feat:` commit but no breaking change was merged since
- **THEN** the proposed version is `1.3.0`

#### Scenario: Breaking change on a stable version
- **WHEN** the current version is `1.2.3` and a breaking change was merged since
- **THEN** the proposed version is `2.0.0`

#### Scenario: Breaking change before 1.0.0
- **WHEN** the current version is `0.3.1` and a breaking change was merged since
- **THEN** the proposed version is `0.4.0`

### Requirement: Merging the release pull request publishes the release
The system SHALL create a `v<version>` Git tag and a published GitHub Release with the changelog entries as notes when the release pull request is merged. It MUST NOT publish a release before that merge.

#### Scenario: Release pull request merged
- **WHEN** a maintainer merges the release pull request for version `0.1.0`
- **THEN** the tag `v0.1.0` and a GitHub Release with that version's notes are created
- **AND** `CHANGELOG.md` and `version.txt` on `main` contain version `0.1.0`

#### Scenario: Release pull request left open
- **WHEN** a release pull request is open and has not been merged
- **THEN** no tag or GitHub Release exists for the proposed version

### Requirement: Template repositories do not release themselves
The system SHALL skip release automation in a repository marked as a GitHub template, so that projects created from it start with no release history.

#### Scenario: Push to the template repository
- **WHEN** a releasable commit is pushed to `main` in a repository marked as a template
- **THEN** the release job is skipped and no release pull request, tag or GitHub Release is created

#### Scenario: New project created from the template
- **WHEN** a project is created from the template and receives its first releasable commit
- **THEN** release automation runs there without any committed file having to be edited or reset

### Requirement: Release automation works without a custom secret
The system SHALL run with the repository's built-in GitHub Actions token by default, and SHALL use the `RELEASE_PLEASE_TOKEN` secret instead when it is defined.

#### Scenario: No secret defined
- **WHEN** `RELEASE_PLEASE_TOKEN` is not defined and GitHub Actions is allowed to create pull requests
- **THEN** release pull requests and releases are created with the built-in token

#### Scenario: Secret defined
- **WHEN** `RELEASE_PLEASE_TOKEN` is defined
- **THEN** release pull requests are created with that token, so the project's other workflows run on them

### Requirement: Release automation can be re-run manually
The system SHALL allow a maintainer to start release automation manually, without pushing a commit.

#### Scenario: Retry after fixing a repository setting
- **WHEN** a run failed because of a missing repository permission, and a maintainer fixes the setting and starts the workflow manually
- **THEN** the release pull request is created from the commits already on `main`

### Requirement: Release process is documented
The project SHALL include a release guide covering the required repository settings, the commit convention, the optional token and how to adapt the release type to the project's language.

#### Scenario: Maintainer sets up a new project
- **WHEN** a maintainer of a newly created project follows the release guide
- **THEN** they can enable release automation without consulting external documentation
