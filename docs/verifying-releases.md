# Verifying releases

Before extracting Hopper, check the archive you intend to install. A checksum
answers "Did I get the bytes listed for this release?" A build attestation
answers "Did the expected workflow sign these bytes for this Git tag?"
Neither check requires installing Hopper or supplying an Azure key.

## 1. Check the archive against the release's digest list

This example uses the **Linux x64 (glibc)** archive from the
[Hopper v2.4.0 release](https://github.com/SchwartzKamel/hopper/releases/tag/v2.4.0).
Use a current GitHub CLI (`gh auth login` if needed). Start in an empty
directory, or one containing just the archive you already downloaded.

```sh
archive=hopper-2.4.0-linux-x64.tar.gz
gh release download v2.4.0 --repo SchwartzKamel/hopper --skip-existing \
  --pattern "$archive" --pattern digests.txt &&
  sha256sum "$archive" | grep -Fx -f - digests.txt
```

The last command prints the row from `digests.txt` only if **both** the
computed SHA-256 and the filename match. If there is no match, stop. A match
alone does not identify the builder: someone replacing both files could make
them agree.

For another platform, set `archive` to its exact `.tar.gz` or `.zip` asset
name, not the source-code download or an extracted executable. On macOS use
`shasum -a 256` in place of `sha256sum`.

## 2. Verify the archive's provenance

Attestations for every release up to v2.4.0 name the repository as it was at
build time: `SchwartzKamel/azure-openai-cli`. Use `--owner SchwartzKamel` for
the lookup. The owner alone is not specific enough: require the release
workflow under its signing name and the exact Git tag.

```sh
gh attestation verify "$archive" --owner SchwartzKamel \
  --signer-workflow SchwartzKamel/azure-openai-cli/.github/workflows/release.yml \
  --source-ref refs/tags/v2.4.0
```

A zero exit status means the attestation for this archive met those checks.
For a release built **after** the rename, use `SchwartzKamel/hopper/.github/workflows/release.yml`
as the signer and substitute its Git tag. A different signer is not the expected build.
After both steps pass, `tar -tzf "$archive"` lists the Linux archive, including
`hopper-2.4.0-linux-x64/hopper`, without running it. Extract that verified
copy to continue with the [first run](../README.md#first-run).

## Optional: inspect the software bill of materials (SBOM)

To see which components and versions the CycloneDX inventory declares, use `jq`:

```sh
sbom=hopper-2.4.0-linux-x64.sbom.json
gh release download v2.4.0 --repo SchwartzKamel/hopper --pattern "$sbom" &&
  jq -r '.components[] | [.name, .version] | @tsv' "$sbom"
```

This is inspection, not verification. The [release workflow](../.github/workflows/release.yml)
uploads the JSON beside the archive. The archive is the attestation subject;
neither that attestation nor `digests.txt` covers the separate SBOM.

## If you use the container instead

The Git tag is `v2.4.0`; the image tag is `2.4.0` (no `v`). The v2.4.0
image was mirrored to `ghcr.io/schwartzkamel/hopper` by digest, not rebuilt
or re-signed. Its original attestation covers the **image digest**, not a
movable tag or the archive checksum. With Docker Buildx, resolve the tag once,
verify that digest, and pull only the digest that passed:

```sh
image=ghcr.io/schwartzkamel/hopper
digest=$(docker buildx imagetools inspect "$image:2.4.0" --format '{{.Manifest.Digest}}') &&
  gh attestation verify "oci://$image@$digest" --owner SchwartzKamel \
    --signer-workflow SchwartzKamel/azure-openai-cli/.github/workflows/release.yml \
    --source-ref refs/tags/v2.4.0 &&
  docker pull "$image@$digest"
```

## If a check fails

Do not run an unverified download. A DNS error, timeout, or sign-in failure
while fetching the attestation means you do not have a verdict; restore access
and retry. For a digest or signer mismatch, check the asset name and tag. If
the mismatch persists on a fresh download, [report it privately](../SECURITY.md#8-reporting-vulnerabilities).
