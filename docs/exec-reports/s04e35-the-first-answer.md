# S04E35 -- *The First Answer*

> *Eight readers try to install Hopper. A version number convinces exactly none of them that chat works.*

**Commit:** `(this commit)`

**Branch:** `docs/first-answer-audit` (documentation PR)

**Runtime:** one audit and revision session

**Director:** Larry David (showrunner role, filled by the session lead)

**Cast:** eight distinct reviewers across three waves

## The pitch

The old front door asked newcomers to choose a provider, a build, and a guide before they knew what success looked like. Someone with only GitHub Copilot could follow those directions perfectly and still fail: Hopper checks for an Azure endpoint and key before routing normal chat.

The [README](../../README.md#first-run) now takes a reader from one Hopper install to one reply. The [Copilot recipe](../config-reference.md#github-copilot) keeps the existing direct API call; no SDK, CLI integration, or speed claim was added. The same rule shaped release docs: download Hopper once. `az-ai` is a compatibility command in that package, not another release to choose.

## Executive summary: eight reader stories

| Reader | What they can do now | How they know it worked |
|---|---|---|
| Lloyd Braun, junior developer | A Windows newcomer whose wizard said "saved" can set the key at a hidden PowerShell prompt and run `.\hopper.exe --raw "Say hello in five words."` in the same window. | A reply appears. Another `--version` check wouldn't diagnose the wizard's save/load path mismatch. |
| Kramer, senior engineer | A Copilot subscriber with Azure configured can map an entitled model to `copilot` without installing the SDK or forwarding an Azure key. | In the release-binary fixture, the selected model reached `/responses` with the separate GitHub credential. A registry listing doesn't prove entitlement. |
| Costanza, principal engineer | An Ollama-only developer can get a local reply without inventing Azure settings. With Hopper's prerequisites met, they can explicitly map that same model to loopback. | A reply from Ollama proves Ollama works; a fresh request in its server log from `hopper --offline` distinguishes the Hopper path. |
| Elaine, technical writer | A scripter can go from the first Azure answer to [extracting a ticket ID](../use-cases.md#extract-a-ticket-id-for-a-script) without detouring into contributor instructions. | The fixture returned exactly `DOC-42` on stdout, with no trailing newline. |
| Mr. Pitt, project manager | A maintainer deciding whether to ship can cite a first answer and a separate Copilot request instead of a green setup screen. | The fixture captured both destinations and the raw stdout bytes. It tested neither a live subscription nor a native GUI hotkey. |
| FDR, devil's advocate | A downloader can distinguish the archive's checksum from evidence that the expected release workflow signed it. | All six hashes matched. DNS blocked retrieval of the attestation bundle here: **no provenance verdict**, not a pass. |
| Mr. Lippman, release manager | A first-time release captain can find the Windows ARM64 ZIP, check it against `digests.txt`, and distinguish its provenance from the adjacent dependency inventory. | The ZIP contained `hopper.exe` and its `az-ai.cmd` shim. All 13 expected asset names matched; the image digest is a separate verification target. |
| Bob Sacamano, packaging lead | An operator with old `az-ai` instructions can choose the published Homebrew tap, Scoop bucket, or in-repo Nix flake, then check `hopper --version --short`. | Seven pins in the three rolling manifests matched the release. Homebrew has a recorded tap install; a matching pin is not a native Scoop install or Nix build. |

## Scene-by-scene

### Act I -- What counts as an answer?

Elaine proposed leading with the provider the reader already had. Lloyd's clean-install path and Kramer's routing trace showed why that fails for a Copilot-only reader. Elaine withdrew it. Mr. Pitt kept the one-line pipe for returning users but required a reply, not `--version` or a green `--doctor`, to finish the newcomer path.

### Act II -- Fleet dispatch

| Wave | Reviewers | Decision |
|---|---|---|
| 1: follow the old docs | Lloyd, Kramer, Elaine | Separate install, authenticated chat, and script output. Replace diagnostics that printed key material. |
| 2: challenge the draft | Lloyd, Kramer, Elaine, Costanza, Mr. Pitt, FDR | Make the Azure wizard choice explicit. Keep direct Copilot and local routes distinct. Link the verification procedure rather than dropping the evidence to shorten the README. |
| 3: follow a release downstream | Mr. Lippman, Bob Sacamano | Use one current product name from tag to package manager. Preserve historical pins and signer names where a verifier needs them. |

### Act III -- Follow the published bytes

The Linux x64 v2.4.0 executable made the documented requests against isolated loopback fixtures, not a paid provider. Azure used its deployment and API key; Copilot used its model and separate bearer credential. The offline local route reached `/v1/chat/completions` with neither credential. A clean environment reproduced the missing-Azure startup error. The Windows ZIPs were inspected, not executed.

## What shipped

- **Production code:** none. No SDK, dependency, manifest, workflow, tag, or release changed.
- **Tests:** no new application tests. Reader checks covered the released binary, archive contents, manifest pins, and the clipboard guide's YAML.
- **Docs:** a shorter [README](../../README.md), [task map](../README.md), platform-aware setup, configuration and clipboard guides, and a consistent [release procedure](../process/release.md).
- **Not shipped:** removing the Azure startup gate, reconciling wizard paths, or changing diagnostics. Those require code changes, not stronger wording. Historical release records retain their original artifact names.

## Lessons from this episode

1. A version number, a configured route, a live reply, and a verified signer answer different questions. Say which one a command establishes.
2. Keep the primary path short by linking platform exceptions **before** a command would fail, not by hiding them after it.
3. Use current names to choose downloads and historical names to verify old signatures. Replacing every old name would break the verification instructions again.

## Metrics

- **Reader impact:** the README went from 660 to 134 lines. Eight stories, six archive digests and layouts checked, seven package pins matched. Test delta: zero.
- **Diff:** 37 Markdown files, 1,668 lines added and 7,779 removed, including this report.
- **Preflight:** Markdown only; .NET preflight skipped. Changed-file Markdown lint, ASCII, local links and inbound anchors passed. Both Espanso YAML fragments parsed; 31 shell snippets and the profile JSON passed syntax checks. No GUI invocation is implied.
- **CI at push time:** not yet run; the PR is the record of hosted checks. No live model entitlement, native Windows GUI, Nix build, or attestation verification is claimed.

## Credits

Lloyd, Kramer and Elaine followed and rewrote the first-run paths. Costanza and FDR challenged what a successful command proves; Mr. Pitt set the acceptance criteria. Mr. Lippman and Bob traced one published version through the release and packaging guides. The docs commit carries the `Co-authored-by: Copilot` trailer.
