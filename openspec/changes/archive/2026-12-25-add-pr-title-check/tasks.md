# Tasks

## 1. Workflow

- [x] 1.1 Create `.github/workflows/pr-title.yml` with the triggers, permissions, `pr-title` job name, token and pinned action from design.md; verify `actionlint` reports no errors (for example with the `rhysd/actionlint` Docker image)
- [x] 1.2 Verify that the pinned commit matches the `v6.1.4` tag with `git ls-remote --tags https://github.com/amannn/action-semantic-pull-request.git v6.1.4`
- [x] 1.3 Outside the repository, run the pinned action's `dist/index.js` against a local stub of the pull request API, with the same inputs as the workflow; verify that every title in the "Pull request titles follow Conventional Commits" scenarios of `specs/pull-request-title-check/spec.md` gives the expected result, and that the error for `feature: add CSV export` lists the accepted types

## 2. Documentation

- [x] 2.1 Add a section on the title check after "Write commits" in `docs/releasing.md`: accepted types and format, how to fix a failed check, why it relies on squash merging, and how to customize `types`; verify the type list matches the spec and that the example workflow snippet passes `actionlint`
- [x] 2.2 In the same section, explain how to make `pr-title` a required check and that `RELEASE_PLEASE_TOKEN` must be defined first; verify the check name matches the job in the workflow and that the text agrees with "When to add `RELEASE_PLEASE_TOKEN`"
- [x] 2.3 Add the title check to "What is handled" in `readme.md`; verify it does not contradict the "Linting workflows" entry under "What is out of scope"

## Workflow follow-up

- Open the pull request for this change with an invalid title and confirm that `pr-title` fails. Edit it to `ci: add pull request title check` and confirm that the check succeeds without a new commit, then push a commit and confirm that it runs again.
