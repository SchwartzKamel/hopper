# Release procedure

Hopper has one release stream. A Git tag `vX.Y.Z` publishes one version of Hopper, not separate versions of `hopper` and `az-ai`. Use the [release runbook](../runbooks/release-runbook.md) for commands and the [pre-release checklist](../release/pre-release-checklist.md) for sign-offs.

## Before tagging

1. Pick the version under the [SemVer policy](../release/semver-policy.md). Match it in [`<Version>`](../../azureopenai-cli/AzureOpenAI_CLI.csproj) and review the `[Unreleased]` notes with the release manager.
2. With the version change committed and **before** moving those notes, run `make release-precheck`. It checks the clean tree, nonempty `[Unreleased]`, version against the latest tag, install references in the README, and open high-severity findings. It does not check hosted CI.
3. Promote the reviewed notes to `## [X.Y.Z] -- YYYY-MM-DD` in the [changelog](../../CHANGELOG.md); leave `[Unreleased]` for the next cycle. Without the matching **versioned** section, the release body generator fails. Run the checklist gates and confirm CI on the exact commit before tagging.

## What the tag publishes

The [release workflow](../../.github/workflows/release.yml) reruns CI, stages six platform archives, uploads one CycloneDX SBOM per archive and `digests.txt` for the six archives, and publishes the OCI image. Provenance is generated for the archives and the image digest, not for each SBOM. The [artifact inventory](../release/artifact-inventory.md) gives the names; the [image policy](../release/ghcr-tag-lifecycle.md) explains the tags.

## Before announcing

Check the published notes and all expected files against the inventory, [verify the artifacts](../verifying-releases.md), and run `hopper --version --short` from a verified archive on a supported platform. A version match proves the program runs, not that anyone's model credentials work. Complete the [package-manager handoff](../runbooks/packaging-publish.md) against the published digests.

If publication is incomplete, check which artifacts or image digests are **already public** before considering a retry. Never move a published tag or rebuild over released bytes. Correct a notes-only error in the release body; ship changed bytes under a new version.
