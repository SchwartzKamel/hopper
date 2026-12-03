# Packaging -- distribution channels for `hopper`

> "You need it on Homebrew? I know a guy. Scoop bucket? Done. Nix flake? Already wired."
> -- Bob Sacamano

The three tracking manifests pin the **v2.4.0** release of `hopper`. Choose a guide for install and verification:

| Guide | Tracking manifest | Targets |
|---|---|---|
| [Homebrew tap](../docs/distribution/homebrew.md) | [hopper.rb](homebrew/Formula/hopper.rb) | Apple Silicon macOS; x64 or ARM64 Linux (glibc) |
| [Scoop bucket](../docs/distribution/scoop.md) | [hopper.json](scoop/hopper.json) | Windows x64 or ARM64 |
| [In-repo Nix flake](../docs/distribution/nix.md) | [flake.nix](nix/flake.nix) | `x86_64-linux`, `aarch64-darwin` |

The Homebrew tap and Scoop bucket mirror this directory. The [v2.4.0 tap install](../docs/exec-reports/s04e32-the-tap.md)
was verified; the Scoop and Nix pins match the release digests, but a Scoop install on Windows and a Nix run remain unverified.

The [release workflow](../.github/workflows/release.yml) uses [tarball/stage.sh](tarball/stage.sh) to produce
`hopper-<version>-<rid>.tar.gz` (Linux and macOS) or `.zip` (Windows). Each archive extracts to `hopper-<version>-<rid>/`
with `hopper` (`hopper.exe` on Windows), its `az-ai` compatibility alias, `LICENSE`, `NOTICE`, `THIRD_PARTY_NOTICES.md`
and `README.md`. The workflow verifies the archives before upload; it does not update the tracking manifests.

## Historical pins

The `az-ai@<version>` files under [Homebrew](homebrew/Formula/) and [Scoop](scoop/versions/), and the `az-ai_2_0_*`
attributes in the Nix flake, record earlier versions. Some entries record attempts without published archives or
verified hashes. They are not another current release line. The [v2 cutover decision](../docs/v2-cutover-decision.md)
documents why these entries exist.

## Release checklist (for Lippman)

On every tagged release:

- [ ] Cut the release in `CHANGELOG.md`: rename `## [Unreleased]` to `## [X.Y.Z] -- date` and start a fresh
      `[Unreleased]`. The release body is built from that exact section by `scripts/release-notes.sh`; with no such
      section the release job fails and nothing is published.
- [ ] Bump `<Version>` in `azureopenai-cli/AzureOpenAI_CLI.csproj`. The archives take their name from it, and
      `scripts/verify-archive.py` fails the build job if the version in the name is not the tag.
- [ ] Run the rehearsal on the release branch (`gh workflow run packaging-rehearsal.yml --ref <branch>`), or merge a
      pull request that touches packaging, which runs it automatically. It stages and verifies all six RIDs.
- [ ] Run `packaging/tarball/stage.sh <rid>` for each target RID to build
      the tarballs (binary + LICENSE + NOTICE + THIRD_PARTY_NOTICES.md +
      README.md).
- [ ] After the release is published, regenerate the pins from its `digests.txt` and run `python3 scripts/check-manifests.py`
      (it fetches the digests itself). A manifest bumped before its release exists fails the check, by design.
- [ ] Follow the [packaging publish runbook](../docs/runbooks/packaging-publish.md) for the tap and bucket mirrors.
- [ ] Confirm `NOTICE` + `THIRD_PARTY_NOTICES.md` are present in every
      staged tarball and in each manifest's install phase (Puddy gate).
- [ ] Verify fresh-machine install on each platform before advertising in
      the top-level README (per Puddy).
