# Release Runbook

Cut one release of **Hopper**. Pushing the approved tag starts the
[production workflow](../../.github/workflows/release.yml); it is not a rehearsal.
Use the [pre-release checklist](../release/pre-release-checklist.md) for the
decision to tag and the [artifact inventory](../release/artifact-inventory.md)
for the decision to announce.

## 0. Inputs

Work from the repository root. Record `VERSION` (the proposed `X.Y.Z`), `TAG`
(`vX.Y.Z`), and the UTC release date in the release PR. `SHA` is the **full
commit ID on `main`** that passed CI after the release changes merged.
The [SemVer policy](../release/semver-policy.md) applies to the whole release,
not separately to commands, archives or packages.

## 1. Pre-flight checklist

Start from an up-to-date `main`. Open a release PR with the proposed bump,
reason and checklist. Use `make preflight` for formatting, build, solution
tests and integration gates; attach the results. Review the packaging
rehearsal results on PRs that change the archive or its inputs. A rehearsal
builds and checks packages; it does not produce a release.

## 2. Version bump + CHANGELOG

1. Set `<Version>` in [`azureopenai-cli/AzureOpenAI_CLI.csproj`](../../azureopenai-cli/AzureOpenAI_CLI.csproj).
   Staging reads it; do not hand-version filenames or bump downstream pins yet.
2. With the bump committed on a clean candidate, run `make release-notes-preview`
   and `make release-precheck` **before** emptying `[Unreleased]`.
3. Promote the reviewed notes to `## [X.Y.Z] -- YYYY-MM-DD`, with upgrade
   instructions for breaks, and leave an `[Unreleased]` heading for new work.
   `bash scripts/release-notes.sh "$TAG"` must print the intended version's
   notes. The workflow will not substitute pending notes if that section is missing.
4. Merge through review. Confirm the final SHA, successful CI and gates 1-17
   in the [checklist](../release/pre-release-checklist.md). Get Puddy, Newman,
   Jackie and Elaine's sign-offs; Lippman records the go/no-go.

## 3. Commit + tag ritual

**Only after go:** confirm `SHA` is the approved release commit on `origin/main`
and `TAG` is unused locally and remotely (gate 17). Sign the annotated tag
if a signing key is available:

```sh
git tag -s "$TAG" "$SHA" -m "Hopper $VERSION"
git push origin "refs/tags/$TAG"
```

Without a signing key, use `-a` instead of `-s` and note that in the release
PR. Push only the new tag. Never force-push a release branch, reuse a tag or
point a published version at different bytes.

## 4. Watch the release workflow

Find the run for this tag push, not merely the latest run on `main`:

```sh
gh run list --workflow release.yml --event push --commit "$SHA" --json databaseId,headBranch,headSha,status
# Set RUN_ID to the matching run's databaseId.
gh run watch "$RUN_ID" --exit-status
```

- `ci` runs the reusable CI workflow on the tagged commit.
- After CI, `build-binaries` stages the [published RIDs](../release/artifact-inventory.md#2-per-rid-artifact-matrix).
  It [checks each archive](../../scripts/verify-archive.py) against the tag
  and required contents before attestation/upload. It runs the CLI and alias
  only where the matrix enables execution; each leg uploads a CycloneDX SBOM.
- In parallel with the binaries, `docker-publish` builds the root `Dockerfile`,
  pushes the image to GHCR and attests its digest.
- `release` waits for both jobs. It computes `digests.txt` from the archives
  and creates the GitHub Release with the [generated body](../../scripts/release-body.sh)
  and the assets in the inventory.

## 5. Recovery levers (when the run goes red)

### 5.1 Rerun failed legs only

Inspect `gh run view "$RUN_ID" --log-failed` and determine what is already
public, including the image. For a transient failure **before the affected
outputs were published**, `gh run rerun "$RUN_ID" --failed` retries failed jobs
and their dependents without rebuilding successful producers. Do not retry
a job that would overwrite a published archive or versioned image.

### 5.2 The `workflow_dispatch` HTTP 422 trap

Manual dispatch requires a workflow with `workflow_dispatch` at the chosen
ref. Old tags may lack it even when `main` has it. Use the existing failed
run where safe; never move a tag to add a trigger. Do not dispatch a second
production run merely to inspect a release.

### 5.3 Fix forward with a new tag

If a fix changes source, packaging or workflow, correct it on `main`, choose
the next version under the SemVer policy and repeat the gates. Preserve the
failed tag and link the diagnosis. A runner outage alone is not permission
to drop a supported RID.

### 5.4 Partial publish -- Docker green, binaries red

The image can be visible before a GitHub Release exists. Hold the
announcement and package-manager updates. If retrying an unpublished binary
leg is safe, let `release` finish; do not repush the existing image. A bad
artifact that is already public needs a fix forward, not a rebuild on its tag.

## 6. Monitor + unblock macOS

If only `osx-arm64` remains queued for 30 minutes, check runner status.
Use the [macOS escalation thresholds](macos-runner-triage.md#4-escalation)
for updates and support; take the actual runner label from `release.yml`.

## 7. Post-publish verification

Run [gate 19: inventory validation](../release/artifact-inventory.md#6-validation).
Compare **names**, not just the asset count. Check the six archive hashes,
verify provenance for each archive and the GHCR image **by digest**, and
confirm the expected signer workflow and tag. An SBOM is a dependency
inventory, not a signature. [Verification instructions](../verifying-releases.md)
cover the pre-rename signer as well. Record the results and image digest in
the release PR. On a matching host, enter the verified archive's extracted
directory. `./hopper --version --short` (`.\hopper.exe --version --short`
in PowerShell) must print `VERSION`; do not smoke-test an older copy on `PATH`.

## 8. Hash-sync to packaging manifests

After verification, Lippman opens the hash-sync PR for the rolling Homebrew,
Scoop and Nix manifests. Use this release's `digests.txt`; a local rebuild
is not a substitute. Follow the [packaging publish runbook](packaging-publish.md)
for the pin check and Bob's mirror publish. Leave historical pins alone.

## 9. Post-publish handoffs

- **Bob and Puddy:** confirm the mirror results and record what was actually
  installed on which platform. A manifest hash check is not a runtime test.
- **Lippman:** check the generated notes and any upgrade callout. Coordinate
  the announcement with Bob; ask Keith to refresh affected demos. Do not
  announce a channel whose verification failed.

## 10. Rollback

Stop distribution, identify the affected tag and advise users which previous
verified version or [image digest](../release/ghcr-tag-lifecycle.md) to pin.
Revert bad tracking-manifest changes by reviewed PR and have Bob mirror the
correction. Keep the bad release record with a warning and link to its
replacement or advisory. Handle security incidents via [SECURITY.md](../../SECURITY.md).
Fix forward; do not delete the tag, swap out a download or move a versioned image.

## 11. Common failure modes

| Symptom | First check |
|---|---|
| Archive version differs from the tag | Compare the tagged project `<Version>` to `TAG` without `v`. Do not rename the built file to hide drift. |
| No GitHub Release after the image appears | Inspect the binary jobs, `release` job and exact-version CHANGELOG section. Do not rerun the image build. |
| A hash or signer does not match | Stop. Confirm the tag, asset name, signer repo and workflow with Newman before any handoff. |
| A rolling manifest points at a missing file | Check the URL and pin against the published inventory; correct the manifest, not the public artifact. |

## 12. After the release

Close out checklist gates 18-20 with the run, verification record and
hash-sync handoff. Keep unshipped changes under `[Unreleased]` or in the
tracker, not in the published notes. Record any recovery decision for the next cut.
