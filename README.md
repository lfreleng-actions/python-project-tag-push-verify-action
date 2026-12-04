<!--
# SPDX-License-Identifier: Apache-2.0
# SPDX-FileCopyrightText: 2025 The Linux Foundation
-->

# 🐍 Check Pushed Tag Matches Project Version

> [!WARNING]
> **Deprecated:** this action will get no further development. The
> repository will become archived; workflows that reference its
> existing tags and commits keep working after that.
> [`lfreleng-actions/python-build-action`](https://github.com/lfreleng-actions/python-build-action)
> makes this check itself, and
> [`lfreleng-actions/build-metadata-action`](https://github.com/lfreleng-actions/build-metadata-action)
> supplies the version for any other workflow: see
> [Migrating](#migrating).

Checks a pushed tag matches the declared Python project version

## python-project-tag-push-verify-action

## Migrating

### A project built with python-build-action

[`python-build-action`](https://github.com/lfreleng-actions/python-build-action)
makes this check on each tag push of a statically versioned project,
and stops the build when the tag does not name the declared version.
Releases before v2.2.1 call this action for it. From v2.2.1 the action
compares the two itself. A workflow that builds with it needs no step
of its own: remove the one that called this action.

### Any other workflow

Read the declared version with release v0.13.5 or later of
[`build-metadata-action`](https://github.com/lfreleng-actions/build-metadata-action),
and compare it with the tag:

<!-- markdownlint-disable MD013 -->

```yaml
- name: 'Read the declared project version'
  id: metadata
  uses: lfreleng-actions/build-metadata-action@0000000000000000000000000000000000000000  # REPLACE: vX.Y.Z
  with:
    project_type: 'python'
    use_version_extract: 'false'
    include_environment: 'false'
    artifact_upload: 'false'
    output_format: ''
    python_offline_mode: 'true'

- name: 'Check pushed tag matches project version'
  if: github.ref_type == 'tag' && steps.metadata.outputs.python_versioning_type != 'dynamic'
  shell: bash
  env:
    PUSHED_TAG: ${{ github.ref_name }}
    PROJECT_VERSION: ${{ steps.metadata.outputs.project_version }}
  run: |
    if [ -z "$PROJECT_VERSION" ]; then
      echo 'Error: the project declares no version ❌'
      exit 1
    fi
    if [ "$PUSHED_TAG" != "$PROJECT_VERSION" ] &&
      [ "${PUSHED_TAG#v}" != "$PROJECT_VERSION" ]; then
      echo 'Error: pushed tag does NOT match Python project version ❌'
      exit 1
    fi
    echo 'Pushed tag matches version in Python project ✅'
```

<!-- markdownlint-enable MD013 -->

- Pin the action to the commit SHA of the release you choose, in place
  of the placeholder.
- `project_type: 'python'` stops a `package.json` or `go.mod` beside
  the Python files from naming a different project.
- `use_version_extract: 'false'` keeps `project_version` to the version
  the project's files declare. With the default, a project that
  declares none reports the version of its latest tag, and the second
  step would compare the pushed tag with itself.
- The other four inputs keep the first step quiet: no probe of the
  runner, no uploaded artefact, no job summary and no query for current
  Python releases.
- Add `path_prefix` when the project does not sit at the repository
  root.
- The second step takes the tag and the version through `env:` rather
  than expanding them inside `run:`, which keeps their values out of
  the shell script.

Expect the first step to take longer than this action did: it sets up
Go and builds the action's binary on each run.

### Input and output mapping

<!-- markdownlint-disable MD013 -->

| This action                | The steps above                                     |
| -------------------------- | --------------------------------------------------- |
| `path_prefix`              | `path_prefix` of `build-metadata-action`            |
| `exit_on_fail: false`      | `continue-on-error: true` on the second step        |
| `match`: `true` or `false` | The second step's `outcome`: `success` or `failure` |
| `matched_tag`              | `steps.metadata.outputs.project_version`; see below |

<!-- markdownlint-enable MD013 -->

This action reported `matched_tag` with any leading `v` stripped, so on
a match it held the declared version: `1.2.3` for the tag `v1.2.3`.
`github.ref_name` holds the tag as pushed, `v1.2.3`. Where a later step
used `matched_tag`, give it `steps.metadata.outputs.project_version`,
which the second step has checked against the tag.

### Differences

1. **Dynamic versioning.** For a dynamically versioned project
   `python-project-version-action` reports the word `dynamic` as the
   version, and this action compares the tag with that word, so the
   check fails. The second step above does not run for such a project.
2. **Other pushes.** Away from a tag push this action compares an empty
   tag with the version, and fails, so its callers ran it under
   `if: startsWith(github.ref, 'refs/tags/')`. The second step above
   carries the condition itself.
3. **A version in another file.** When `pyproject.toml` names the
   project but holds no version, this action reads on to `setup.cfg`
   and then `setup.py`. `build-metadata-action` reads no further, and
   the second step then fails for want of a declared version.

## Inputs

<!-- markdownlint-disable MD013 -->

| Variable Name | Required | Default | Description                                    |
| ------------- | -------- | ------- | ---------------------------------------------- |
| exit_on_fail  | False    | True    | Action will exit with an error on mismatch     |
| path_prefix   | False    | .       | Directory path to the repository/project files |

<!-- markdownlint-enable MD013 -->

## Outputs

<!-- markdownlint-disable MD013 -->

| Variable Name | Description                                                      |
| ------------- | ---------------------------------------------------------------- |
| match         | Set true when pushed tag matches declared Python project version |
| matched_tag   | Matched tag/version value                                        |

<!-- markdownlint-enable MD013 -->

## Implementation Details

Git tags often contain a leading "v" character/prefix. If an initial comparison
check fails, this action will strip it and perform a second comparison.
