# bakerboy448/.github

Shared community health files, issue and PR templates, and reusable workflows for `bakerboy448` repositories. The shared Renovate preset is [`renovate-automerge.json`](https://github.com/baker-scripts/.github/blob/main/renovate-automerge.json) in `baker-scripts/.github`.

## Reusable workflows

### `release-calver.yml`

Publishes a GitHub release tagged with a calendar version after the caller has validated a commit.

| Item | Behavior |
| --- | --- |
| Tag format | `yyyy.mm.dd`, then `yyyy.mm.dd.2`, `yyyy.mm.dd.3` for further releases on the same UTC day. No `v` prefix. |
| Tag allocation | Reads existing calver tags and release records, so a draft left by a failed run is resumed with the same tag. |
| No-op cases | The SHA already carries a calver tag, a newer calver tag already contains it (superseded), or the default branch is ahead of it with changed workflow files. GitHub refuses a release at such a commit; the next release covers it. |
| Notes | Built with a pinned `git-cliff` from the commits since the previous calver tag, grouped by conventional-commit type, plus a compare link. |
| Publish | Creates a draft against the exact SHA, then publishes it as Latest. |
| Runner | `runner` input; default `[self-hosted, Linux, X64, hetzner]`. Public repositories pass `'"ubuntu-latest"'`: self-hosted runners serve private repositories only. |
| Concurrency | One release job per repository, queued, never cancelled. |

Inputs:

| Input | Type | Default | Meaning |
| --- | --- | --- | --- |
| `sha` | string, required | none | Commit already validated by the caller. The workflow releases this SHA, not the branch tip. |
| `prerelease` | boolean | `false` | Publish as a prerelease that never becomes Latest. |
| `runner` | string (JSON) | `'["self-hosted","Linux","X64","hetzner"]'` | `runs-on` value. A public repository passes `'"ubuntu-latest"'`. |

The calling job needs `permissions: contents: write`.

#### Adopt it in a repository

1. Keep the repository's validation in a job of its own `ci.yml` that runs on `push` to the default branch.
2. Add a `release` job that waits for validation and passes the pushed SHA.
3. Pin the `uses:` ref to a full commit SHA of this repository.

```yaml
  release:
    needs: [validate]
    if: github.event_name == 'push' && needs.validate.result == 'success'
    permissions:
      contents: write
    uses: bakerboy448/.github/.github/workflows/release-calver.yml@<full-sha>
    with:
      sha: ${{ github.sha }}
```

Use conventional commit subjects (`feat:`, `fix:`, `ci:`) or the `New:` and `Fixed:` prefixes so the notes group correctly.

### `release-calver-gated.yml`

For repositories whose validation is split across several workflow files. A `workflow_run` list is an OR trigger, so this workflow queries the push runs of every listed workflow for the SHA and calls `release-calver.yml` only when all of them succeeded. Any other state defers the release until a later workflow completion re-evaluates the same SHA.

| Input | Meaning |
| --- | --- |
| `sha` | `github.event.workflow_run.head_sha` |
| `required_workflows` | Comma-separated workflow files that run on every push; a missing or unfinished run defers the release. |
| `optional_workflows` | Comma-separated path-filtered workflow files; no run for the SHA means inapplicable, a run must succeed. |
| `prerelease` | As in `release-calver.yml`. |
| `runner` | As in `release-calver.yml`; passed through to it. |

The caller is a small `release.yml` triggered by `workflow_run` of those workflows, with `permissions: contents: write` and `actions: read`. Deployment workflows stay out of both lists.

```yaml
"on":
  workflow_run:
    workflows: [CI, Pre-commit]
    types: [completed]
    branches: [main]
jobs:
  release:
    if: github.event.workflow_run.event == 'push' && github.event.workflow_run.conclusion == 'success'
    permissions:
      contents: write
      actions: read
    uses: bakerboy448/.github/.github/workflows/release-calver-gated.yml@<full-sha>
    with:
      sha: ${{ github.event.workflow_run.head_sha }}
      required_workflows: ci.yml,pre-commit.yml
```

### `pre-commit.yml`

Runs `pre-commit run --all-files` with a pinned pre-commit version. It takes one input, `runner`, with the same default as `release-calver.yml`; a public repository passes `'"ubuntu-latest"'`.

```yaml
jobs:
  pre-commit:
    uses: bakerboy448/.github/.github/workflows/pre-commit.yml@<full-sha>
    with:
      runner: '"ubuntu-latest"'
```

## Development

- Run `pre-commit install` once per clone; it installs the commit and push hooks.
- Commit-stage hooks run the same lint, format, and check hooks CI runs, so a local commit fails the way CI would.
- This repo has no separate test suite; CI runs the same hooks.
- Run everything with `pre-commit run --all-files --hook-stage pre-push`.
