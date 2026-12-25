# Design

## Context

See proposal.md for motivation. The only existing workflow is `.github/workflows/release-please.yml`, which sets the conventions to follow: actions pinned to a commit, empty workflow-level permissions, and guidance in `docs/releasing.md`. That guide already recommends squash merging with a conventional title. The repository has no language toolchain.

## Goals / Non-Goals

**Goals:**
- Work in a derived project with no configuration.
- Keep the workflow to a single step, with no script to maintain.

**Non-Goals:**
- Tamper-proof enforcement (see Risks).
- Support for merge queues. The action only handles pull request events.

## Decisions

### Use `amannn/action-semantic-pull-request`
It checks the title only, needs no checkout or toolchain, reads the current title from the API (so re-running an old run stays accurate), and gives clear errors.

Alternatives considered:
- *A shell step with a regular expression*: no dependency, but the template would own the pattern, the error messages and the safe handling of untrusted titles.
- *commitlint*: also covers commits, but needs Node.js, packages and a configuration file.

### Pin the action to a commit
Use v6.1.4 at commit `66e72920af32222769c386d81f89656ebcb6d6d5`, with the version in a trailing comment, as in the release workflow.

### Trigger on `pull_request`, not `pull_request_target`
The activity types are `opened`, `reopened`, `edited` and `synchronize`. `edited` is not a default type and must be listed. `synchronize` is needed because check results are attached to the latest commit.

`pull_request` gives forks a read-only token, which is enough here. `pull_request_target` would add privileges the check does not need, and GitHub blocks it by default in public repositories since December 2, 2026.

### Least privilege
Workflow-level `permissions` is empty; the job gets only `pull-requests: read`. The built-in token is passed through the `GITHUB_TOKEN` environment variable, as the action expects.

### Keep the action's default types
The defaults are exactly the types in the spec, so no `types` input is set. The guide shows how to add one. A custom list replaces the defaults, so the example must include all wanted types.

### Do not enable `validateSingleCommit`
For a pull request with one commit, GitHub proposes that commit's message for the squash commit unless the repository uses the pull request title by default. `docs/releasing.md` already recommends that setting. Checking the commit as well would force contributors to amend it for no benefit once the setting is on.

### Run in the template repository too
Unlike releases, the check leaves nothing behind for derived projects to inherit, so it has no `is_template` condition.

### Name the job `pr-title`
The job name is what maintainers select in branch protection. Workflow, file and job share the name, and the guide states it.

### Extend `docs/releasing.md`
A section after "Write commits" keeps the convention and its check together, instead of adding a second guide.

## Risks / Trade-offs

- [Making the check required blocks release pull requests, because those created with the built-in token do not trigger workflows] → The guide tells maintainers to define `RELEASE_PLEASE_TOKEN` first.
- [A valid title does not guarantee a valid commit on `main`: merge and rebase merges keep the original commits, and the squash message can be edited] → The guide says the check is useful with squash merging and points to the title setting.
- [The workflow file comes from the pull request, so a contributor could disable the check in it] → Accepted: this prevents mistakes, and the change is visible in review.
- [GitHub may hold runs from first-time fork contributors until a maintainer approves them] → Standard GitHub behavior; the check runs after approval.
- [`pull_request` workflows do not run while the pull request has merge conflicts] → The check runs once the conflict is resolved, before any merge is possible.
- [Bots may open pull requests with other titles] → Configure the bot's title prefix. The check only blocks if it is required.

## Migration Plan

1. Merge the change. Pull requests that are already open are checked at their next push or edit.
2. Optionally make `pr-title` a required check, as described in the guide.
3. To roll back, first remove `pr-title` from the required checks if it was added, then delete the workflow and its documentation.
