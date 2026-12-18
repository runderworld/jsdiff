<!-- setup-npm-fork-for-publishing -->
## Preparing an npm fork release

This repository publishes `@runderworld/jsdiff` from the fork `runderworld/jsdiff`. Its upstream is `kpdecker/jsdiff`.

To prepare and publish a release from an upstream pull request, run this from the repository root:

```sh
npx --yes @runderworld/setup-npm-fork-for-publishing@latest release --pr <upstream-pr-number> --source-branch <upstream-branch> --publish-version <new-version>
```

For a guided walkthrough, run `npx --yes @runderworld/setup-npm-fork-for-publishing@latest` and choose **Prepare and publish a release**, or run it with only `release` to skip the menu. The CLI will prompt for any missing PR, branch, and version values.

The CLI rebases the PR onto the selected upstream branch, sets the package version, pushes `copilot/release-<new-version>` to the fork, then asks before dispatching the publish workflow. Do not publish from the local machine. The workflow tests and publishes the scoped package after checks pass. If a PR is already merged into the selected branch, the CLI uses that branch without replaying the PR commits. If rebasing conflicts, the CLI starts a GitHub Copilot agent task on `copilot/backport-<new-version>`. Review and merge the agent's pull request, then rerun the same command to finalize and publish; the CLI does not publish before that merge.

For an already prepared release branch, the CLI also accepts `release --base-version <base-version> --publish-version <new-version>`.

The only setup placeholder is exactly `0.0.0`; never publish a placeholder prerelease such as `0.0.0-stage` or any additional placeholder version. Setup configures Trusted Publishing immediately. npm requires its first successful OIDC publish within two days; if the first real release is delayed beyond that, the expired publisher must be revoked and recreated before release.

To renew an expired publisher, run `npm trust list @runderworld/jsdiff`, revoke its expired ID with `npm trust revoke @runderworld/jsdiff --id <trust-id>`, then run `npx --yes @runderworld/setup-npm-fork-for-publishing@latest trust`. The existing `0.0.0` package is reused.

Configured upstream branch map (major version to branch):
```json
{}
```
