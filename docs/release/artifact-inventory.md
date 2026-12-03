# Release artifact inventory

Hopper is the only product released. For a current Hopper tag `vX.Y.Z`, expect **13 uploaded
GitHub Release assets** (six archives, six SBOMs and one `digests.txt`) and **one
GHCR image**. The image is not a fourteenth download. Use this list for
[checklist gate 19](pre-release-checklist.md) and [verify provenance](../verifying-releases.md)
before running a download or passing its hash to a package manager.

## 1. Supported RIDs

A runtime identifier (RID) selects the operating system, CPU and, on Linux x64,
libc. The `build-binaries` matrix in the [release workflow](../../.github/workflows/release.yml)
defines which RIDs ship. Local build targets are not a release matrix: there is
no Intel macOS (`osx-x64`) download.

## 2. Per-RID artifact matrix

The archive name is `hopper-<version>-<rid>.tar.gz` (`.zip` on Windows).
`<version>` has **no leading `v`**. The CycloneDX JSON software bill of materials
(SBOM) uses the same stem, not the archive extension. For example, on `v2.4.0`:

| Platform | Archive | SBOM |
|---|---|---|
| Linux x64 (glibc) | `hopper-2.4.0-linux-x64.tar.gz` | `hopper-2.4.0-linux-x64.sbom.json` |
| Linux x64 (musl) | `hopper-2.4.0-linux-musl-x64.tar.gz` | `hopper-2.4.0-linux-musl-x64.sbom.json` |
| Linux ARM64 | `hopper-2.4.0-linux-arm64.tar.gz` | `hopper-2.4.0-linux-arm64.sbom.json` |
| macOS Apple Silicon | `hopper-2.4.0-osx-arm64.tar.gz` | `hopper-2.4.0-osx-arm64.sbom.json` |
| Windows x64 | `hopper-2.4.0-win-x64.zip` | `hopper-2.4.0-win-x64.sbom.json` |
| Windows ARM64 | `hopper-2.4.0-win-arm64.zip` | `hopper-2.4.0-win-arm64.sbom.json` |

Each archive extracts to `hopper-<version>-<rid>/`. The [staging script](../../packaging/tarball/stage.sh)
puts the native `hopper` (`hopper.exe` on Windows) beside `LICENSE`, `NOTICE`,
`THIRD_PARTY_NOTICES.md` and `README.md`. `az-ai` is a compatibility name for
that same program: a hard link (or identical copy) on Unix, `az-ai.cmd` on Windows.

`digests.txt` contains the SHA-256 and filename of each **archive**. There is
no separate `.sha256` or `.sig` download. GitHub's automatic source-code links
are not uploaded binaries and do not count toward the 13 assets.

## 3. Container artifacts

`docker-publish` pushes `ghcr.io/schwartzkamel/hopper:<version>` and attests
the **pushed image digest**. Resolve the version tag and record the digest
separately; it is not in `digests.txt`. See the [image tag policy](ghcr-tag-lifecycle.md)
for floating tags and how to pin a deployment.

## 4. GitHub Release body

[The body generator](../../scripts/release-body.sh) uses the CHANGELOG section for
the exact tag version, then adds the image pull command, archive table, provenance
instructions, package managers and archive checksums. Missing or empty version
notes stop creation of the GitHub Release; `[Unreleased]` is not a fallback.

## 5. Downstream packaging (what consumes this inventory)

Homebrew, Scoop and Nix pin the published archive bytes, not local builds.
After gate 19, follow the [packaging handoff](../runbooks/packaging-publish.md)
to check the rolling manifests against this tag's `digests.txt`. Do not change
historical pins to describe a new release.

## 6. Validation

From an empty directory on Linux, list the uploaded names, compare with section 2
for the chosen tag, then check all six archives:

```sh
TAG=v2.4.0
gh release view "$TAG" --repo SchwartzKamel/hopper --json assets --jq '.assets[].name'
gh release download "$TAG" --repo SchwartzKamel/hopper --pattern 'hopper-*' --pattern digests.txt
sha256sum --check digests.txt
```

Require one `OK` for **each** archive name in the matrix, with no omissions
or duplicates. A matching hash is not proof of origin:

1. Verify **each archive**, for example
   `gh attestation verify "hopper-${TAG#v}-linux-x64.tar.gz" --owner SchwartzKamel --source-ref "refs/tags/$TAG"`.
   The SBOMs are uploaded alongside the archives; they are **not** attestation subjects.
2. Read the manifest `Digest:` from `docker buildx imagetools inspect "ghcr.io/schwartzkamel/hopper:${TAG#v}"`.
   Set `DIGEST` to that full `sha256:...` value and verify
   `gh attestation verify "oci://ghcr.io/schwartzkamel/hopper@$DIGEST" --owner SchwartzKamel --source-ref "refs/tags/$TAG"`.
3. Check the signer **repository, workflow and tag**, not just the owner.
   Expect `SchwartzKamel/hopper` and `.github/workflows/release.yml@refs/tags/<tag>`.
   Through `v2.4.0` the signer repository is `SchwartzKamel/azure-openai-cli`
   (before the rename); this is why verification uses `--owner SchwartzKamel`.
   Record the tag, run, verified image digest and results in the release PR.

A missing file, failed checksum or unexpected signer is a **no-go** for
distribution. See [Verifying releases](../verifying-releases.md); do not
replace published bytes or move the tag to make a check pass.

## 7. Per-release digest log

For Hopper, use `digests.txt` on the release being verified. The entry below is
a historical record, not today's filename template or another release channel.

### 7.1 v2.0.6 -- 2026-04-22

| Historical archive | Recorded SHA-256 |
|---|---|
| `az-ai-v2-2.0.6-linux-x64.tar.gz` | `732e422724379b40d3efdfc34d455cf21a56705fdaee46ec378897bde3082c31` |
| `az-ai-v2-2.0.6-linux-musl-x64.tar.gz` | `98d8d6d88f701b3c721454e2ef121d5d56dc39498f6b4c33f9ae0f14703476ed` |
| `az-ai-v2-2.0.6-osx-arm64.tar.gz` | `5794a415c04a12bf26ace35c87bc7075dc55205fc5f101f589cf7fe64ae13c74` |
| `az-ai-v2-2.0.6-win-x64.zip` | `adf391813bd1206d544ff81b1315d59e5d6c85e758fd5b25819f440e631f66df` |

The [v2.0.6 release](https://github.com/SchwartzKamel/hopper/releases/tag/v2.0.6)
image at `ghcr.io/schwartzkamel/azure-openai-cli/az-ai-v2:2.0.6` had manifest
digest `sha256:b609f695e2e174ed118ce0422f40056f5a13c49da6d3d594b02220c62a84cfba`.
