# Design

## Context

See proposal.md for motivation. The repository has no workflows, language toolchain or tags, and its default branch is `main`. Two constraints shape the approach:

- release-please stores its state in committed files (the manifest, `CHANGELOG.md`, `version.txt`). "Use this template" copies those files into the new project, but not tags, releases, secrets or repository settings.
- The repository is not currently marked as a template on GitHub (`is_template` is `false`).

## Goals / Non-Goals

**Goals:**
- A derived project works after changing one repository setting, with no file edits.
- Changing language means editing configuration, not the workflow.

**Non-Goals:**
- Versioning the template itself.
- Any job that runs after a release, such as publishing. The guide shows where to add one.

## Decisions

### Manifest configuration instead of inline action inputs
The workflow passes only the token. Everything else lives in `release-please-config.json` and `.release-please-manifest.json`, the action's default paths. The inline `release-type` input is shorter but allows no further customization, and the spec needs `initial-version` and `bump-minor-pre-major`.

### `simple` release type at the root
Root package `.` uses:

| Key | Value | Why |
| --- | --- | --- |
| `release-type` | `simple` | Needs only `version.txt` and a changelog. Types such as `node` or `python` expect files the template does not have. |
| `initial-version` | `0.1.0` | release-please's default for this type is `1.0.0`, which claims stability too early. |
| `bump-minor-pre-major` | `true` | Keeps breaking changes below `1.0.0` until the maintainer decides otherwise. |
| `include-component-in-tag` | `false` | Gives `v0.1.0` tags with no component prefix. |

The manifest starts as `{}`, meaning "never released". `version.txt` starts at `0.0.0` and must be committed, because release-please updates it but does not create it.

### Skip the job in template repositories
The job has the condition `if: ${{ !github.event.repository.is_template }}`. Derived projects are not templates, so the job runs there automatically.

Alternatives considered:
- *Release the template and document a reset*: every new project would inherit the template's version and changelog until someone remembered the reset.
- *Compare against a hard-coded repository name*: breaks if the template is renamed or forked.

### Built-in token by default, optional secret
The token is `${{ secrets.RELEASE_PLEASE_TOKEN || github.token }}`. The built-in token needs no setup, but events it creates do not trigger other workflows, so CI does not run on release pull requests. Projects with required checks define the secret, as a fine-grained personal access token or equivalent. Requiring it from the start would make every new project fail until it is created.

### Pin the action to a commit
Use `googleapis/release-please-action` v5.0.4 at commit `27f1e904f8f8f51ba798e71484ab92895a74d0dc`, with the version in a trailing comment. The action has write access, and a tag such as `v5` can be moved. The cost is manual updates until a tool such as Dependabot is added.

### Least privilege and serialized runs
The workflow-level `permissions` is empty. The job gets `contents`, `issues` and `pull-requests` write access, which upstream documents as required. A `concurrency` group without cancellation stops two close pushes from racing on the same pull request or interrupting a release.

### Triggers
`push` to `main`, plus `workflow_dispatch` so that a failed first run can be retried.

### Guide in `docs/releasing.md`
A README would be copied into each project and then overwritten. A separate guide stays useful in derived projects.

## Risks / Trade-offs

- [This repository is not marked as a template, so the job would run here] → Enable the setting before merging. If it is missed, close the release pull request without merging it; no state is written to `main` until a merge.
- [Derived projects do not inherit "Allow GitHub Actions to create and approve pull requests", so the first run fails] → It is the first step in the guide, and manual dispatch allows a retry.
- [Commits that ignore the convention are silently left out of releases] → The guide explains the convention and recommends squash merging with a conventional pull request title. Enforcement is a possible later change.
- [A derived project uses a default branch other than `main`] → The guide names the trigger line to change.

## Migration Plan

1. Mark this repository as a template in its GitHub settings.
2. Merge the change and confirm that the job is skipped here.
3. To roll back, delete the added files. Nothing else depends on them.

Existing projects that adopt these files must set their current version in the manifest, for example `{".": "1.4.0"}`. The guide covers this.
