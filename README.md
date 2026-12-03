# hopper ⚡

Pipe text into `hopper`, give it an instruction, and get the answer on stdout. It's a single native executable for shell scripts, text expanders, and one-off questions.

```sh
printf '%s' 'teh meeting is at noon' | hopper --raw --system 'Fix spelling. Return only the corrected text.'
```

**Hopper is the only current release.** If you used Azure OpenAI CLI, `az-ai` still works as a compatibility command in the same package. Your `~/.config/az-ai/` settings and `AZUREOPENAI*` variables haven't moved.

[![CI](https://github.com/SchwartzKamel/hopper/actions/workflows/ci.yml/badge.svg)](https://github.com/SchwartzKamel/hopper/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**[Install](#install)** · **[Get your first answer](#first-run)** · **[Use GitHub Copilot models](#github-copilot)** · **[Browse recipes](docs/use-cases.md)**

## Install

**Homebrew** (Apple Silicon macOS or Linux):

```sh
brew install schwartzkamel/tap/hopper
```

**Scoop** (Windows PowerShell):

```powershell
scoop bucket add schwartzkamel https://github.com/SchwartzKamel/scoop-bucket
scoop install schwartzkamel/hopper
```

**No package manager?** Download the `hopper-<version>-<platform>` archive for your platform from [Releases](https://github.com/SchwartzKamel/hopper/releases/latest) and extract it. No .NET runtime is required. From the extracted folder, use `./hopper` on Linux/macOS or `.\hopper.exe` in PowerShell wherever the examples say `hopper`. For use from any directory, add that folder to `PATH`.

| Platform | Archive ending |
|---|---|
| Linux x64 | `linux-x64.tar.gz` (glibc) or `linux-musl-x64.tar.gz` (Alpine) |
| Linux ARM64 | `linux-arm64.tar.gz` |
| macOS, Apple Silicon | `osx-arm64.tar.gz` |
| Windows | `win-x64.zip` or `win-arm64.zip` |

`hopper --version --short` prints the installed version without credentials. For Intel macOS, [build from source](docs/onboarding.md) or use the [container image](#container-image). To check a download before running it, see [Verifying releases](docs/verifying-releases.md).

## First run

For an Azure chat request, you need an [Azure OpenAI resource](https://learn.microsoft.com/azure/ai-services/openai/how-to/create-resource), its endpoint and key, and the **deployment name** you assigned in Azure (not necessarily the model's catalog name).

1. On Linux, macOS, or WSL with the default config location, run `hopper --setup` in a terminal. At `Pick [openai]:`, type **azure**; pressing Enter alone selects OpenAI on a clean install. Enter the HTTPS resource URL (no API path), key, and deployment name. Press Enter at **Add another provider?** to finish. On native Windows, with a custom `XDG_CONFIG_HOME`, or in CI, follow [Azure setup by environment](docs/prerequisites.md) instead.
2. Ask for one answer:

   ```sh
   hopper --raw "Say hello in five words."
   ```

Only the reply goes to stdout, for example `Hello, how are you today?` (wording varies). This call uses your deployment; `--version` and `--help` do not. If the call fails, `hopper --doctor` checks DNS and whether credentials are present without printing the key. It does **not** check whether a key is valid. See [help with a missing setting, 401, or 404](docs/prerequisites.md#troubleshooting).

### GitHub Copilot

Hopper calls the GitHub Copilot API **directly**. You don't need the Copilot SDK or the Copilot CLI. **Normal chat still checks for a configured Azure endpoint and key before choosing a provider**, so a Copilot subscription alone is not enough to start from a clean install.

With Azure configured, a GitHub account authorized for the model, and `gh` signed in (or a Copilot token supplied), try this in a POSIX shell:

```sh
AZ_AI_COMPAT_MODELS=copilot:gpt-6-luna hopper --model gpt-6-luna "Reply with OK."
```

The mapping sends that model to Copilot using your **GitHub credential**, not your Azure key. If the same ID is also routed to a configured Foundry endpoint, Foundry wins. `--provider copilot` alone does not create the mapping. See [Copilot tokens, PowerShell, and persistent routes](docs/config-reference.md#github-copilot).

## Execution modes

| I want to... | Start with | Guide |
|---|---|---|
| Ask a question or process stdin | `hopper "..."` or `hopper --raw "..."` | [Text and pipes](docs/use-cases-standard.md) |
| Let the model use a specific tool | `hopper --agent --tools datetime "What day is it?"` | [Agent mode](docs/use-cases-agent.md) |
| Retry a task against a check I supply | `hopper --ralph --validate "dotnet test" "..."` | [Ralph loops](docs/use-cases-ralph-squad.md) |
| Reuse a role with its own tools and history | `hopper --squad-init`, then `hopper --personas` | [Personas](docs/persona-guide.md) |
| Generate a PNG | `hopper --image --output cat.png "A cat in a top hat"` | [Image generation](#image-generation) |
| Connect a tool server or automate Git | `hopper mcp serve` or `hopper --jsonl "..."` | [Git, MCP, and plugins](docs/use-cases-git-and-agent-interop.md) |

`--raw` is an output choice, not a different model: it omits decoration and the trailing newline. Use `--json` for a single structured reply, `--jsonl` for streaming events, or `--code` for fenced code blocks. For the complete flag list, run `hopper --help`.

## Configuration

For Azure, set `AZUREOPENAIENDPOINT`, `AZUREOPENAIAPI`, and `AZUREOPENAIMODEL` as described in [Prerequisites](docs/prerequisites.md). Existing environment variables win over the auto-loaded `~/.config/az-ai/env`. Keep keys out of project files and shell history: the built-in wizard writes **plaintext**, not a system keychain. On Unix it sets file mode `0600`; on Windows the file inherits the user's existing access rules.

### Choosing a provider and model

`--model <id>` chooses a model for one call. **For chat, the model's configured route determines where the request goes:**

1. A match in `AZURE_FOUNDRY_MODELS` with `AZURE_FOUNDRY_ENDPOINT` set goes to **Foundry / GitHub Models**.
2. A `preset:model` match in `AZ_AI_COMPAT_MODELS` goes to that preset: `copilot`, `openai`, `groq`, `together`, `cloudflare`, or `llamacpp`.
3. Otherwise Hopper uses the **Azure OpenAI** deployment.

`--models` lists configured aliases and Azure/Foundry settings; `hopper models list` reads Hopper's local model registry. Neither queries your provider for models your account can access. `--why-this-model` explains the local model pick without making a request. With several Azure deployments, `--prefer cost` ranks them by registry tier; `latency` and `quality` need tiers in a custom registry. `--estimate` estimates cost without sending the prompt.

See the [configuration reference](docs/config-reference.md) for aliases, profiles, env-file format, and provider examples. The [capability gate](docs/adr/ADR-013-capability-gate.md) explains why some model and flag combinations are refused.

### Image generation

Set `AZURE_IMAGE_MODEL` to an image deployment on Azure OpenAI or Foundry. `--image --output cat.png` saves a PNG, attempts to copy it to the clipboard, and prints its path. `--image --raw` writes base64 instead of a file. Image generation cannot be combined with `--agent`, `--ralph`, `--persona`, or `--schema`.

### Espanso / AutoHotkey

First try the pipe at the top of this page in a terminal. Once it works, follow the [Espanso and AutoHotkey guide](docs/espanso-ahk-integration.md) to send selected text or clipboard contents to Hopper and insert the reply.

### Container image

To run Hopper in a container, pass a private env file with `NAME=value` entries (not the wizard's sectioned file):

```sh
docker run --rm --env-file .env ghcr.io/schwartzkamel/hopper:latest "Hello"
```

For deployments, [pin the image by digest](docs/release/ghcr-tag-lifecycle.md) rather than `latest`.

## Performance

The v2.0.6 Linux x64 native binary started in **10.7 ms** (median) on the [reference machine](docs/perf/v2.0.5-baseline.md). That measures CLI startup, not the model's response time.

## Security

Standard chat doesn't give the model Hopper's tools. In agent mode, choose only the tools you need. `--offline` blocks non-loopback provider requests; a local runtime also requires `AZ_AI_LOCAL_PROVIDERS=1`. See the [security policy](SECURITY.md), [credential rotation](docs/incident-runbooks.md), and [telemetry policy](docs/telemetry.md).

## Documentation

| Task | Where to go |
|---|---|
| Find a recipe or a reference | [Documentation map](docs/README.md) · [Recipes by mode](docs/use-cases.md) |
| Score prompts or budget model calls | [Eval suites and CI](docs/prompts/eval-harness.md) · [Cost guide](docs/cost-optimization.md) |
| Use a screen reader or integrate with other locales | [Accessible output](docs/accessibility.md) · [Unicode and locales](docs/i18n.md) |
| Build, contribute, or upgrade | [Source setup](docs/onboarding.md) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) |
| Understand design decisions | [Architecture](ARCHITECTURE.md) · [Decision records](docs/adr/README.md) |

## License

[MIT](LICENSE).
