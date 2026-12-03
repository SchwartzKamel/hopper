# Hopper's software bill of materials (SBOM)

Each Hopper binary archive on [Releases](https://github.com/SchwartzKamel/hopper/releases) has a matching `hopper-<version>-<rid>.sbom.json`. This CycloneDX document lists the .NET dependencies the tool found for that build. Use the SBOM for **your release**, not the dependency list on `main`, to investigate an advisory.

## Find the matching SBOM

For the Linux x64 glibc archive `hopper-2.4.0-linux-x64.tar.gz`, for example:

```sh
gh release download v2.4.0 --repo SchwartzKamel/hopper --pattern 'hopper-2.4.0-linux-x64.sbom.json'
jq -r '.components[] | [.name, .version] | @tsv' hopper-2.4.0-linux-x64.sbom.json
```

Replace the version and platform together. The [artifact inventory](../release/artifact-inventory.md) identifies the other archive names. Compare the component name and version against the advisory; presence in the SBOM is evidence to investigate, not proof the vulnerable code is reachable.

## What the release proves

The [release workflow](../../.github/workflows/release.yml) runs the pinned `dotnet-CycloneDX` tool against `azureopenai-cli/AzureOpenAI_CLI.csproj` for each archive build. It publishes the resulting JSON next to the archive. Release provenance covers the **archive and the OCI image digest**. It does **not** separately attest the SBOM. The binary SBOM is not an inventory of the container's operating-system packages.

See [Verifying releases](../verifying-releases.md) for archive checksums and signing workflows. CI's [container scan](../../.github/workflows/ci.yml) reports vulnerabilities; it does not publish an image SBOM on the release.

## Compare with a tagged checkout

From a clean checkout of the **same tag**, with the .NET 10 SDK:

```sh
dotnet tool restore
dotnet dotnet-CycloneDX azureopenai-cli/AzureOpenAI_CLI.csproj \
  --output . --filename local.sbom.json --output-format Json
jq -r '.components[] | [.name, .version] | @tsv' local.sbom.json | sort
```

Compare the sorted component names and versions with those in the downloaded SBOM. Timestamps and document serial numbers need not be identical. Investigate differences in components, SDK, platform, or restore inputs before drawing a conclusion. For reporting and response, see [Supply chain](supply-chain.md) and the [advisory log](cve-log.md).
