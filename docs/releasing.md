# Releasing

Releases are automated with [release-please](https://github.com/googleapis/release-please). You merge commits into `main`; release-please keeps a release pull request up to date with the next version and changelog. Merging that pull request publishes the release.

## Set up a new project

1. In **Settings > Actions > General > Workflow permissions**, enable **Allow GitHub Actions to create and approve pull requests**. New projects do not inherit this setting from the template, and the workflow fails without it. In an organization, the option may have to be enabled at organization level first.
2. If your default branch is not `main`, change the branch under `on.push.branches` in `.github/workflows/release-please.yml`.
3. Optional: add a `RELEASE_PLEASE_TOKEN` secret (see below).

If a run failed because of a missing setting, fix the setting, then open **Actions > release-please > Run workflow**. There is no need to push a new commit.

### When to add `RELEASE_PLEASE_TOKEN`

By default the workflow uses GitHub's built-in token. GitHub does not start other workflows for pull requests, tags or releases created with that token. Add your own token if:

- your CI must run on release pull requests, for example because branch protection requires its checks;
- another workflow is triggered by a new tag or release.

Create a fine-grained personal access token limited to this repository, with read and write access to **Contents**, **Issues** and **Pull requests**. Save it as a secret named `RELEASE_PLEASE_TOKEN` in **Settings > Secrets and variables > Actions**. The workflow then uses it automatically. Renew it before it expires, or the workflow will fail.

## Write commits

Commits on `main` must follow [Conventional Commits](https://www.conventionalcommits.org/). The type decides the next version:

| Commit | Example | From `1.2.3` | From `0.3.1` |
| --- | --- | --- | --- |
| Fix | `fix: handle empty input` | `1.2.4` | `0.3.2` |
| Feature | `feat: add CSV export` | `1.3.0` | `0.4.0` |
| Breaking change | `feat!: remove the v1 API` | `2.0.0` | `0.4.0` |

- The largest change since the last release wins.
- `!` marks a breaking change on any type. A `BREAKING CHANGE:` footer in the commit message does the same.
- Types such as `chore:`, `ci:` and `docs:` do not trigger a release on their own.
- Commits that do not follow the convention are left out of the changelog without any warning.

If you squash-merge pull requests, only the squashed commit message counts. Give the pull request a conventional title, and in the repository's pull request settings choose the pull request title as the default squash commit message.

## Check pull request titles

The `pr-title` workflow checks every pull request title when the pull request is opened, when its title is edited and when commits are pushed. It needs no setup.

A title must look like `<type>: <description>`, for example `feat: add CSV export`. A scope and a `!` are optional: `feat(api)!: remove the v1 API`. The type must be lowercase and one of `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore` or `revert`. The scope can be anything.

If the check fails, open it to see the reason, then edit the title. The check runs again by itself; there is no need to push a commit.

Only the title is checked, so the check is useful if you squash-merge with the pull request title as the commit message, as described above. Merge commits and rebase merges keep the original commits, which are not checked.

### Make the check required

By default a failed check is only a warning. To block merging:

1. Add the `RELEASE_PLEASE_TOKEN` secret first (see [above](#when-to-add-release_please_token)). Without it, the check never runs on release pull requests and they cannot be merged.
2. Open a pull request, so that GitHub knows the check.
3. In **Settings > Rules > Rulesets**, create a branch ruleset that targets `main`, enable **Require status checks to pass** and add `pr-title`.

If a release pull request was already open when you added the secret, close and reopen it to start the check.

### Change the accepted types

Add a `types` list to the step in `.github/workflows/pr-title.yml`. It replaces the default list, so include every type you want to keep. This example adds `deps`:

```yaml
    steps:
      - uses: amannn/action-semantic-pull-request@66e72920af32222769c386d81f89656ebcb6d6d5 # v6.1.4
        env:
          GITHUB_TOKEN: ${{ github.token }}
        with:
          types: |
            feat
            fix
            docs
            style
            refactor
            perf
            test
            build
            ci
            chore
            revert
            deps
```

Keep `chore`, which release pull requests use. The action has [other options](https://github.com/amannn/action-semantic-pull-request#configuration), for example to restrict scopes.

## Publish a release

1. Open the pull request titled `chore(main): release <version>`. It appears after the first `fix`, `feat` or breaking change, and is updated as more commits are merged.
2. Review the version and changelog.
3. Merge it when you want to release.

The workflow then creates the `v<version>` tag and a GitHub Release with the changelog entries. `CHANGELOG.md`, `version.txt` and `.release-please-manifest.json` are updated by the pull request itself, so do not edit them by hand.

The first release is `0.1.0`. To choose a version yourself, for example to move to `1.0.0`, push a commit with a `Release-As` footer:

```sh
git commit --allow-empty -m "chore: release 1.0.0" -m "Release-As: 1.0.0"
```

## Adapt it to your project

### Use a language-specific release type

The default `simple` type only updates `CHANGELOG.md` and `version.txt`. To update your language's own version file instead, change `release-type` in `release-please-config.json`. For a Node.js project:

```json
{
  "$schema": "https://raw.githubusercontent.com/googleapis/release-please/main/schemas/config.json",
  "packages": {
    ".": {
      "release-type": "node",
      "initial-version": "0.1.0",
      "bump-minor-pre-major": true,
      "include-component-in-tag": false
    }
  }
}
```

Then delete `version.txt`, which is only used by `simple`. The files your type expects, such as `package.json` for `node`, must already exist. Other types include `python`, `go`, `rust`, `java` and `php`; see the [full list](https://github.com/googleapis/release-please#strategy-language-types-supported).

### Add releases to an existing project

If the project already has a version, set it in `.release-please-manifest.json` before the first run:

```json
{
  ".": "1.4.0"
}
```

Set `version.txt` to the same version if you use the `simple` type. The repository should also have a `v1.4.0` tag: without it, the next changelog also lists older commits.

### Publish a package after a release

Add an `id` to the release step, expose its result, and add a job that depends on it in `.github/workflows/release-please.yml`:

```yaml
jobs:
  release-please:
    # Keep the existing `if`, `runs-on` and `permissions`.
    outputs:
      release_created: ${{ steps.release.outputs.release_created }}
      tag_name: ${{ steps.release.outputs.tag_name }}
    steps:
      - id: release
        # Keep the existing `uses` and `with`.

  publish:
    needs: release-please
    if: ${{ needs.release-please.outputs.release_created == 'true' }}
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ needs.release-please.outputs.tag_name }}
      # Add your publishing steps here.
```

This works with the built-in token, because the job is part of the same workflow run.

## Why the job is skipped in the template

The workflow skips repositories marked as templates in **Settings > General > Template repository**. A release would commit a version and changelog, and every project created from the template would inherit them. Projects created from a template are not templates themselves, so releases work there without changing any file.
