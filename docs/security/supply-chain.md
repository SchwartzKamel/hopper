# Supply-Chain Disclosure

> *Hello. Newman.* The supply chain is where trust decisions happen before
> you ever read a line of our code. This is where we write down the trust
> assumptions so they can be audited.

**Status:** Canonical
**Owner:** Newman (security) + Jerry (dependency upgrades) + Mr. Lippman
(release mechanics).

---

## 1. Overview

| Layer | Source | Pinning | Verification |
|---|---|---|---|
| Base container image | `mcr.microsoft.com/dotnet/runtime-deps:10.0-alpine` | Digest in the root [Dockerfile](../../Dockerfile) | A change to the upstream tag does not change this pin |
| .NET SDK (build) | `mcr.microsoft.com/dotnet/sdk:10.0-alpine` | Digest in the build stage of the same Dockerfile | Re-pinned on SDK upgrades |
| NuGet packages | `nuget.org` (default feed) | Versions declared in the CLI project | Resolved dependency inventory in the release SBOM |
| GitHub Actions | `@<commit-sha>` comment-annotated | **SHA-pinned**, not `@v4` float | Dependabot + manual review |
| SBOM generator | `CycloneDX.NET` via `dotnet tool restore` | `.config/dotnet-tools.json` lock | Reproducible from tag |

---

## 2. NuGet -- transitive pinning

`dotnet restore` reads the `PackageReference` entries in the
[CLI project](../../azureopenai-cli/AzureOpenAI_CLI.csproj). A version
in the project is not a lockfile for the resolved dependency graph.
Use the [SBOM from the exact Hopper release](sbom.md) when reviewing
what the release build resolved.

To eliminate transitive drift entirely, enable the lockfile:

```xml
<!-- Not currently enabled; tracked as follow-on work -->
<PropertyGroup>
  <RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>
  <RestoreLockedMode>true</RestoreLockedMode>
</PropertyGroup>
```

When enabled, `packages.lock.json` pins every transitive dep by exact
version and content hash. An SBOM records what was resolved; it does not
make future restores reproduce those bytes.

### Direct NuGet dependencies (v2, as of 2026-04-22)

Live truth is the SBOM; the snapshot below is a *reader convenience*:

| Package | Version | Role |
|---|---|---|
| `Microsoft.Agents.AI` | `1.1.0` | MAF parent agent runtime |
| `Microsoft.Agents.AI.OpenAI` | `1.1.0` | OpenAI channel for MAF |
| `Azure.AI.OpenAI` | `2.1.0` (GA) | Azure OpenAI client SDK |
| `dotenv.net` | `3.1.2` | `.env` parsing |
| `OpenTelemetry` + `.Api` + `.Exporter.OpenTelemetryProtocol` | `1.15.2` | Opt-in telemetry (OTLP) |

For the full transitive closure, pull the SBOM from the release.

---

## 3. Feed trust

- **Default feed:** `https://api.nuget.org/v3/index.json`. No private
  mirror, no pull-through cache.
- **Alternate feeds:** **none configured** in the repo. Any `nuget.config`
  addition must land via PR and inherits branch-protection review --
  treat new feeds like new production dependencies.
- **Prerelease policy:** v2 deliberately dropped the `Azure.AI.OpenAI
  2.3.0-beta.1` prerelease in favor of the `2.1.0` GA (see
  `docs/security/reaudit-v2-phase5.md`). New prereleases require
  sign-off from Newman + Jerry.

---

## 4. Build provenance

The [release workflow](../../.github/workflows/release.yml) attests each Hopper archive
and the OCI image digest. The attestation ties the subject digest to the build workflow
and source commit. A matching checksum alone does not identify who built an artifact.

Follow [Verifying releases](../verifying-releases.md) for the archive and image commands
and the expected signer before and after the repository rename. The [CycloneDX SBOM](sbom.md)
ships alongside its archive but is not separately attested.

---

## 5. Base-image hygiene

Check the `FROM` lines in the [Dockerfile](../../Dockerfile) at the release
tag. To update a base, review the new Microsoft image digest, change the
pin in a PR, then rebuild and review the [CI image scan](../../.github/workflows/ci.yml).
Ship changed image bytes in a new Hopper release; don't rebuild over a published version.

---

## 6. GitHub Actions posture

- **All third-party actions pinned by commit SHA** with a `# v<tag>`
  comment. See `.github/workflows/ci.yml` and `release.yml` -- every `uses:`
  line is pinned.
- **Release permissions:** `contents: read` by default. The binary and image jobs
  receive attestation permissions, the image job can publish packages, and the
  final release job can upload assets. See the [workflow](../../.github/workflows/release.yml).
- **Dependabot:** enabled for `github-actions` ecosystem to flag action
  version drift.

---

## 7. Disclosure + response

If a supply-chain compromise is suspected (upstream package takeover,
registry outage with substitutions, malicious workflow run):

1. **Treat it as a security incident.** Open a private advisory per
   [`SECURITY.md` § 8](../../SECURITY.md#8-reporting-vulnerabilities).
2. **Capture the SBOM** of the last-known-good release and the suspect
   release. Compare components and investigate changes; an SBOM diff alone
   does not establish exposure.
3. **Rotate release tokens** (`GITHUB_TOKEN` scope review; NuGet.org API
   keys if we ever publish packages).
4. **Document in [`cve-log.md`](./cve-log.md).** Even a false alarm
   earns a row so future responders know it was investigated.

---

## 8. Residual risk

| ID | Risk | Compensating control | Owner |
|---|---|---|---|
| S-1 | NuGet lockfile not enforced; transitive drift between restores | SBOM at release is canonical | Jerry |
| S-2 | No separate `cosign` signature on executables | GitHub build provenance covers the containing archives | Newman |
| S-3 | Container SBOM not published | Binary SBOMs + Trivy report in CI | Newman |
| S-4 | No private NuGet mirror | Reviewed dependency updates and CI vulnerability reports | Jerry + Newman |
| S-5 | No nuget.org-upstream takeover detection between Trivy runs | Incident-response flow (§7) | Newman |

---

## 9. See also

- [`docs/security/sbom.md`](./sbom.md) -- CycloneDX generation + freshness.
- [`docs/security/scanners.md`](./scanners.md) -- Trivy / Grype.
- [`docs/security/cve-log.md`](./cve-log.md) -- advisory register.
- [`docs/runbooks/threat-model-v2.md`](../runbooks/threat-model-v2.md) § T-5.
- `SECURITY.md` § 7 -- high-level policy.

---

*Trust is a chain. We're writing down every link.* -- Newman
