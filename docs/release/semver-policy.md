# SemVer policy -- Hopper

Choose **one version for Hopper**. A Git tag `vX.Y.Z`, the `hopper` command,
its release archives and the GHCR version tag all describe the same release.
The `az-ai` compatibility alias does not get its own version, image or tag.

## 1. The rule in one paragraph

Under [Semantic Versioning](https://semver.org/spec/v2.0.0.html), choose
**MAJOR** when existing users must change something, **MINOR** for a new
capability that keeps existing uses working, and **PATCH** for a compatible
fix. Apply the highest bump warranted by the changes since the last release.
Docs alone can wait for the next release; they do not require a tag.

## 2. What counts as a "user-visible contract"

1. **CLI:** command and flag names, accepted values, defaults and precedence.
2. **Exit status:** the documented code for each success or failure mode.
3. **Machine output:** the meaning and framing of `--raw`, `--json`, `--jsonl`
   and `--short`, including what a caller can safely read from stdout.
4. **Persisted configuration:** documented file locations, schemas and defaults.
   Existing settings must still load after an upgrade.
5. **Environment variables:** documented names and meanings, including
   `AZUREOPENAI*` and `AZ_AI_*`. The project rename did not rename these.
6. **Prompts and squads:** persona names, `.squad.json` fields, tool access
   and resolution order. Wording is a separate decision (section 4).
7. **Telemetry:** documented span and attribute names, types and meanings.
8. **Container use:** the [image name and tags](ghcr-tag-lifecycle.md) and
   the entrypoint used by `docker run`.
9. **Downloads:** supported RIDs, the `hopper-<version>-<rid>` filename and
   archive layout that installers consume. See the [artifact inventory](artifact-inventory.md).
10. **Installed commands:** `hopper` and the promised `az-ai` alias. Removing
    the alias would break existing scripts even if `hopper` were unchanged.

## 3. Decision table

| Change | Bump | Reviewer checks |
|---|---|---|
| Remove a flag, command, env var or supported RID; break an existing default, exit code, output format or config schema | MAJOR | Name what breaks and give a migration path. Deprecating first does not make removal a patch. |
| Change the archive naming contract, break an OCI reference or change the entrypoint incompatibly | MAJOR | Check downstream URLs, package managers and deployments, not just CLI callers. |
| Rename a flag while retaining the old spelling and behavior | MINOR | Announce the deprecation; support the alias for at least one minor release. Removal is MAJOR. |
| Add a flag, RID, optional config field, JSON field, env var or new failure status | MINOR | Existing inputs and consumers of documented fields still work. |
| Add a telemetry attribute / rename or remove one | MINOR / MAJOR | Existing dashboards must still work at MINOR. |
| Add a persona, prompt or tool / remove a persona or tool users rely on | MINOR / MAJOR | Apply section 4 to behavior as well as schema. |
| Update a dependency within its major version / take a major dependency update | PATCH / MINOR | Bump higher if Hopper's own contract changes. |
| Change the .NET target major version | MAJOR | Review runtime, AOT binaries, image and RID requirements. |
| Update the Docker base within its distro and libc / switch distro or libc | PATCH / MINOR | A break to a documented runtime requirement is MAJOR. |
| Restore documented behavior, fix a typo or tighten default prose | PATCH | If users may rely on the faulty behavior, flag the fix at MINOR; a documented contract break is MAJOR. |
| Security fix | PATCH if compatible | Document under `Security`. A necessary breaking change still requires MAJOR and migration notes. |
| Docs only / post-release manifest hash-sync | PATCH or no cut / no cut | Hash-sync is a follow-up commit pointing at published bytes; it never changes the tag. |

## 4. Persona / prompt-text changes -- the squishy case

A typo is PATCH. A change to shipped tone, examples, tool guidance or
workflow steps that keeps existing use working is MINOR: summarize the effect
under `Changed`. Removing a relied-on output block or step, breaking the
squad schema, or removing a persona name without an alias is MAJOR.

## 5. Worked examples from the CHANGELOG

These are [historical decisions](../../CHANGELOG.md), not additional release paths.

### 5.1 MAJOR -- v2.0.0

The cutover changed script, configuration and packaging contracts. Users
needed migration instructions, not just a list of new features.

### 5.2 RID exception -- v2.0.4 dropping `osx-x64`

The removal was called out at PATCH after a failed release attempt. Do not
use that exception as precedent: withdrawing a supported download is MAJOR.

### 5.3 MINOR -- additive CLI capabilities

In v2.4.0 users gained `hopper eval` while existing scripts could still
call the bundled alias. The [rename decision](../adr/ADR-016-rebrand-away-from-third-party-marks.md)
records the compatibility promise.

### 5.4 PATCH -- v2.0.2 Dockerfile AOT fix

Repairing an image build restored the promised artifact without changing
what a user passed to the CLI.

## 6. Pre-1.0 and pre-release identifiers

Do not issue `0.x` tags for experiments. A candidate for a major release
needs a reviewed plan: signed immutable pre-release tag, matching versioned
notes, a GitHub Release marked *Pre-release*, and no movement of stable
image tags. Consolidate the notes once at general availability.

Do not use a `v...-rc.N` tag as a dry run. The [production workflow](../../.github/workflows/release.yml)
triggers on **any** `v*` tag and does not set the GitHub Release `prerelease`
flag. The current binary version contract and manifest checker expect bare
`X.Y.Z`; the stable release checklist is not a pre-release publish procedure.

## 7. Historical releases

Old tags, release assets and version-pinned manifests stay as published.
They are records for existing installations, not a maintenance line. Fixes
go into the next Hopper release.

## 8. How a SemVer decision gets made

The author names the affected contract and proposes a bump in the release PR.
The reviewer checks sections 2 and 3. If there is a dispute, Lippman records
the decision and rationale. Put the user impact, breaking-change callout and
migration in the dated CHANGELOG entry, then run the
[pre-release checklist](pre-release-checklist.md).
