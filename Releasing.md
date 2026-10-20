# Releasing

## Automatic PR version

Every push to a same-repository PR targeting `main` checks its `package.json` against the PR base. The workflow sets the PR version to at least one patch above the base and synchronizes `package-lock.json`, `conf.yml`, and the bug-report template. It commits that update to the PR branch. This does **not** create a release.

If another PR merges first, update your branch from `main` before merging. The version workflow then compares against the newer base and bumps the patch again. Protect `main` by requiring PR branches to be up to date before merging.

The workflow writes only to PR branches and dispatches CI for the updated commit; it does not need a bypass for `main`. In **Settings → Actions → General**, allow the `GITHUB_TOKEN` to have read/write permissions so it can update PR branches and start CI.

## Request a release

As the repository owner, add a top-level comment on the PR conversation:

```text
/create-release
```

Optionally choose a higher version:

```text
/create-release 1.2.0
```

The command synchronizes the version files on the PR branch and marks the PR for release. It does not push directly to `main` or create a release before merge. Use a same-repository PR targeting `main`; fork PRs cannot be updated by the bot.

## After merge

Merging a marked PR triggers the release workflow. After build and version checks pass, it creates a **draft** titled `DPRO vX.Y.Z`, tagged `vX.Y.Z`, with `mcpanels.blueprint` attached. Review and publish the draft under GitHub **Releases**. PRs without the `release` label do not create releases.

See the repository [CI workflow](https://github.com/timonmdy/mc-panels/blob/main/.github/workflows/ci.yml), [version workflow](https://github.com/timonmdy/mc-panels/blob/main/.github/workflows/version-pr.yml), and [release workflows](https://github.com/timonmdy/mc-panels/tree/main/.github/workflows).
