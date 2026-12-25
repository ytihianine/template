# pull-request-title-check Specification

## Purpose

Defines how a project created from the template verifies that pull request titles follow Conventional Commits, so that squash-merged changes are picked up correctly by release automation.

## Requirements

### Requirement: Pull request titles follow Conventional Commits
The system SHALL report a successful check when a pull request title has the form `<type>[(scope)][!]: <description>`, and a failed check otherwise. The accepted types SHALL be `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore` and `revert`, in lowercase.

#### Scenario: Title with a type and a description
- **WHEN** a pull request is titled `feat: add CSV export`
- **THEN** the check succeeds

#### Scenario: Title with a scope
- **WHEN** a pull request is titled `fix(parser): handle empty input`
- **THEN** the check succeeds, whatever the scope is

#### Scenario: Breaking change
- **WHEN** a pull request is titled `feat!: remove the v1 API` or `feat(api)!: remove the v1 API`
- **THEN** the check succeeds

#### Scenario: Release pull request title
- **WHEN** a pull request is titled `chore(main): release 0.1.0`
- **THEN** the check succeeds

#### Scenario: Title without a type
- **WHEN** a pull request is titled `Add CSV export`
- **THEN** the check fails

#### Scenario: Unknown type
- **WHEN** a pull request is titled `feature: add CSV export` or `Feat: add CSV export`
- **THEN** the check fails

#### Scenario: Missing description
- **WHEN** a pull request is titled `feat:`
- **THEN** the check fails

### Requirement: Check result reflects the current title
The system SHALL check the title when a pull request is opened or reopened, when its title is edited, and when commits are pushed to it, so that the latest commit always carries a result for the current title.

#### Scenario: Title corrected after a failure
- **WHEN** the check failed and the author edits the title to `fix: handle empty input`
- **THEN** the check runs again and succeeds without a new commit

#### Scenario: Valid title made invalid
- **WHEN** the check succeeded and the title is then edited to `Handle empty input`
- **THEN** the check runs again and fails

#### Scenario: New commits pushed
- **WHEN** commits are pushed to an open pull request
- **THEN** the check reports a result for the new latest commit

### Requirement: Rejected titles are explained
The system SHALL show an error message in the failed check that quotes the title and states what is wrong with it. When the type is missing or unknown, the message SHALL list the accepted types.

#### Scenario: Contributor opens the failed check
- **WHEN** the check fails for the title `feature: add CSV export`
- **THEN** its error message names `feature` as an unknown type and lists the accepted types

### Requirement: Title check works safely on any pull request
The system SHALL check pull requests from forks as well as from the repository's own branches, without any custom secret. It MUST use read-only permissions and MUST NOT run code from the pull request's changes.

#### Scenario: Pull request from a fork
- **WHEN** a contributor opens a pull request from a fork and its workflow run is allowed to start
- **THEN** the title is checked with a read-only token

#### Scenario: New project created from the template
- **WHEN** a project is created from the template and receives its first pull request
- **THEN** the title is checked without any secret, setting or file having to be changed

### Requirement: Title check is documented
The project SHALL document the accepted titles, how to make the check required, its effect on release pull requests created with the built-in token, and how to change the accepted types.

#### Scenario: Maintainer makes the check required
- **WHEN** a maintainer follows the documentation to require the check
- **THEN** they learn the exact check name to select, and that release pull requests need `RELEASE_PLEASE_TOKEN` to receive a result
