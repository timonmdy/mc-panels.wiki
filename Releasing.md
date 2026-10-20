# Releasing

Repository owners can create a draft release by commenting on an issue:

```text
/create-release
```

This increments the patch version from `main` (`0.1.1` → `0.1.2`). To set a version explicitly, use `/create-release 1.2.0`. The version must be greater than the current version.

The release is titled `DPRO vX.Y.Z` and tagged `vX.Y.Z`. The workflow synchronizes `package.json`, `package-lock.json`, and `conf.yml`, runs the typecheck and package build, commits the version bump to `main`, then creates a draft GitHub release with `mcpanels.blueprint` attached.

Because the workflow pushes directly to `main`, branch protection must allow GitHub Actions to bypass the rule for release commits. Keep pull requests and CI required for normal changes.

See the repository [README](https://github.com/timonmdy/mc-panels) and [workflow](https://github.com/timonmdy/mc-panels/blob/main/.github/workflows/create-release.yml).
