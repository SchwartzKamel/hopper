# Installing hopper

Only `hopper` receives new releases. The `az-ai` command is a compatibility alias for the same binary.
The [older version pins](../../packaging/README.md#historical-pins) are history, not a second product to install.

| Install guide | Platforms in the manifest | What has been verified |
|---|---|---|
| [Homebrew tap](homebrew.md) | Apple Silicon macOS; x64 or ARM64 Linux (glibc) | Install from the published tap verified for v2.4.0. |
| [Scoop bucket](scoop.md) | Windows x64 or ARM64 | Release URLs and hashes checked; Windows install not verified. |
| [In-repo Nix flake](nix.md) | `x86_64-linux`, `aarch64-darwin` | Release pins checked; Nix build and run not verified. |

Without a package manager, download the `hopper-<version>-<platform>` archive for your system from
[Releases](https://github.com/SchwartzKamel/hopper/releases/latest) and [verify the download](../verifying-releases.md).
For containers, see [Hopper image tags](../release/ghcr-tag-lifecycle.md). Once installed, follow the [first run](../../README.md#first-run).
