# Pre-release checklist

Copy this table into the Hopper release PR. Record the result or link to
evidence for each gate; for an inapplicable item, name the reason. **Gates
1-17 decide whether to tag. Gates 18-20 decide whether to distribute and
announce.** Use the [release runbook](../runbooks/release-runbook.md) for the
sequence. There is one version to approve.

## Variables

Record the proposed `VERSION` (bare `X.Y.Z`), `TAG` (`v` plus `VERSION`),
UTC release date and, once merged, the exact commit `SHA` on `main`.
Use those values in the commands below, from the repository root.

## The table

Run `make release-precheck` on the **clean candidate with the version bump
committed and `[Unreleased]` still populated**, before promoting the notes in
gate 10. It checks the tree, pending notes, bump, README and open CRITICAL/HIGH
findings; it does not build or test. One passing `make preflight` log supplies the
format, build, unit and integration evidence below.

| # | Gate | Owner | Pass criterion / evidence |
|---|---|---|---|
| 1 | Clean release candidate | Author | Based on current `main`; `git status --short` is empty. |
| 2 | SemVer decision | Lippman | PR identifies the user-visible change and the applicable [bump rule](semver-policy.md#3-decision-table). Reviewer agrees. |
| 3 | Project version | Author | `<Version>` in [`AzureOpenAI_CLI.csproj`](../../azureopenai-cli/AzureOpenAI_CLI.csproj) equals `VERSION`; `TAG` is `vX.Y.Z`. |
| 4 | Version contract | Author | `make release-precheck` passes. The [version contract tests](../../tests/AzureOpenAI_CLI.Tests/VersionContractTests.cs) agree on the CLI, telemetry and project version; staging reads that same project. |
| 5 | Formatting | Author | `make format-check` passes without edits. |
| 6 | Release build | Puddy | `make dotnet-build` succeeds for the solution. |
| 7 | Unit tests | Puddy | `make test` passes the solution suite; no unexplained skips or lost coverage. |
| 8 | Binary smoke | Author | The candidate `hopper --version --short` prints exactly `VERSION` (checked in the integration suite, not against an older binary on `PATH`). |
| 9 | Integration and preflight | Puddy | `make integration-test` exercised the built CLI; `make preflight` passed. Review any skipped checks. |
| 10 | Dated release notes | Elaine | Promote the reviewed entries to `## [X.Y.Z] -- YYYY-MM-DD`, leaving `[Unreleased]` ready for the next change. `bash scripts/release-notes.sh "$TAG"` prints this version's notes. See the [style guide](../CHANGELOG-style-guide.md). |
| 11 | Migration | Elaine | Every breaking change or removal names the affected user and gives an upgrade path. Deprecations name the replacement. |
| 12 | Persona and prompt review | Maestro | Review changed shipped prompts, tools and schemas against [the prompt policy](semver-policy.md#4-persona--prompt-text-changes----the-squishy-case), or record no change. |
| 13 | Security | Newman | Threat-model and dependency changes reviewed; security fixes documented or no security-relevant change confirmed. |
| 14 | Licensing and notices | Jackie | New/removed dependencies audited; `LICENSE`, `NOTICE` and `THIRD_PARTY_NOTICES.md` are current. No unresolved license issues. |
| 15 | User docs | Elaine | Install, help, config, migration and verification instructions agree with the candidate. Historical release records need not be renamed. |
| 16 | CI on release commit | Author | `gh run list --workflow ci.yml --branch main --commit "$SHA" --json headSha,status,conclusion` shows a completed success for that SHA. Required PR checks are green. |
| 17 | Tag unused | Lippman | `git tag --list "$TAG"` is empty. `git ls-remote --exit-code origin "refs/tags/$TAG"` prints nothing and exits **2** (no match); a network error is not clearance. |
| 18 | Tag-triggered workflow | Author | Link the successful `Release` run for the approved tag and SHA: `ci`, then both `build-binaries` and `docker-publish`, then `release`. |
| 19 | Published artifacts and provenance | Author / Newman | Complete [inventory validation](artifact-inventory.md#6-validation): all 13 uploads present, six archive hashes match `digests.txt`, archive and image provenance verified for this tag. Record the image digest in the PR. |
| 20 | Packaging and announcement | Lippman / Bob | Open the post-publish hash-sync PR. Hold the announcement until Bob confirms the [verified mirrors](../runbooks/packaging-publish.md) and Puddy records the install results or a waiver. |

## Sign-offs

Before tagging, record:

- [ ] Puddy (QA): build, unit, smoke and integration evidence.
- [ ] Newman (security): security review and findings.
- [ ] Jackie (licensing): dependencies, licenses and notices cleared.
- [ ] Elaine (docs): notes, migration and user instructions reviewed.
- [ ] Lippman (release): bump, exact SHA, all pre-tag gates and go/no-go.

## No-go triggers (any one blocks the tag)

Stop for missing sign-off, failed required checks, a known regression,
unresolved licensing, missing notes or version drift. Close the prior
release's hash-sync before starting the next. Puddy must review any skipped
test; Bania must review any regression against the last performance baseline.
An exception needs the owner's sign-off, Lippman's written risk decision and
a follow-up ticket; a blank row is not a waiver.

## Post-tag tail (not part of the gate, but not optional)

Gates 18-20 cannot be signed off before the tag exists. From publication,
target T+2h to open the hash-sync PR, T+4h to merge and T+6h for the tap/bucket
handoff. Record the real install results; a verified pin is not an install
test. If provenance, checksums or assets disagree, **stop distribution**.
[Recover or fix forward](../runbooks/release-runbook.md#5-recovery-levers-when-the-run-goes-red);
never move the tag or overwrite published artifacts.
