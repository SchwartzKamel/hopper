# Architecture

> The v1 architecture document has been archived to
> [`docs/archive/ARCHITECTURE-v1.md`](docs/archive/ARCHITECTURE-v1.md).
> It is kept for historical reference only.

## Where the architecture lives

[Hopper's source](azureopenai-cli/) keeps its pre-rename directory name.
Start with the guide for the behavior you want to understand:

| Topic | Canonical doc |
|---|---|
| v2 scope, behavior contracts, and what changed vs v1 | [`docs/release-notes-v2.0.0.md`](docs/release-notes-v2.0.0.md) |
| Migration guide (v1 → v2 flags, env vars, exit codes) | [`docs/migration-v1-to-v2.md`](docs/migration-v1-to-v2.md) |
| Use-case walkthroughs (standard, `--agent`, Ralph, Squad, config) | [`docs/use-cases.md`](docs/use-cases.md) and siblings (`use-cases-agent.md`, `use-cases-ralph-squad.md`, `use-cases-standard.md`, `use-cases-config-integration.md`) |
| Configuration reference (env vars, `~/.azureopenai-cli.json`, precedence) | [`docs/config-reference.md`](docs/config-reference.md) |
| Chat dispatch: Foundry, compatible endpoints (including GitHub Copilot), or Azure | [Provider routing](docs/config-reference.md#provider-routing); [original Foundry decision](docs/adr/ADR-005-foundry-routing.md) |
| Model resolution chain (allowlist, aliases, fallback) | [`docs/adr/ADR-009-default-model-resolution.md`](docs/adr/ADR-009-default-model-resolution.md) |
| Security posture, threat model, vulnerability reporting | [`SECURITY.md`](SECURITY.md) and [`docs/security/`](docs/security/) |
| Observability, logs, metrics, OTEL wiring | [`docs/observability.md`](docs/observability.md) |
| AOT / trim investigation, binary-size budget | [`docs/aot-trim-investigation.md`](docs/aot-trim-investigation.md) |
| Architecture Decision Records | [`docs/adr/`](docs/adr/) |
| Release runbook (cut, publish, hash-sync) | [`docs/runbooks/release-runbook.md`](docs/runbooks/release-runbook.md) |

## Quick orientation

- **Source tree:** `azureopenai-cli/` -- `Program.cs`, `Ralph/`, `Squad/`,
  `Tools/`, `Observability/`, `Cache/`, `Theme.cs`, `UserConfig.cs`,
  `JsonGenerationContext.cs`.
- **Distribution:** one Hopper release, six self-contained native archives,
  and the OCI image `ghcr.io/schwartzkamel/hopper`. `az-ai` is a compatibility
  command in the same install. See the [artifact inventory](docs/release/artifact-inventory.md).
- **Startup sequence:** `DotEnv.Load()` → `LoadConfigEnv()`
  (`~/.config/az-ai/env`, shell `export KEY="value"` format, does not
  overwrite existing env vars) → arg parsing → telemetry init → `RunAsync`.
- **Credentials:** `.env` and `~/.config/az-ai/env` supply credentials at
  runtime. Neither is baked into images; inject via `--env-file` or
  bind-mount. See [`SECURITY.md`](SECURITY.md) §Credential handling and
  [`README.md`](README.md) §Security.
- **Chat client:** normal chat first checks for an Azure endpoint and key.
  `BuildChatClientCore()` in `Program.cs` then routes the resolved model:
  a configured Foundry match takes priority, followed by an `AZ_AI_COMPAT_MODELS`
  mapping, otherwise Azure OpenAI. The [`copilot` preset](docs/config-reference.md#github-copilot)
  uses the GitHub Copilot API and a GitHub credential directly, not the Copilot SDK.
- **Image generation:** `BuildImageClient()` constructs an image client
  for Azure OpenAI or Foundry, not the chat adapter presets. `RunImageGeneration()` sends the
  prompt, saves the PNG (or emits base64 in `--raw` mode), and invokes
  `ClipboardImageWriter` to copy the result to the system clipboard.
  Model resolution: `AZURE_IMAGE_MODEL` > first model in
  `AZURE_FOUNDRY_MODELS` > chat model fallback. Works with Azure OpenAI
  (DALL-E) and Foundry (FLUX.2-pro).
- **Model resolution:** `--model` can select an alias or a literal ID.
  `AZUREOPENAIMODEL`, profiles, and saved defaults feed the picker. Selection
  is separate from network routing; the [configuration reference](docs/config-reference.md#choosing-a-model)
  describes the order and when the allowlist applies.
- **Agent framework:** v2 uses **Microsoft Agent Framework**
  (`Microsoft.Agents.AI`) in-process for tool-calling and Ralph
  iterations -- it does **not** shell out to child CLIs via `Process.Start`
  for subagent delegation. See
  [`docs/release-notes-v2.0.0.md`](docs/release-notes-v2.0.0.md).

## Contributing new architecture content

New architecturally significant decisions land as ADRs in
[`docs/adr/`](docs/adr/) -- see the ADR index there for format and examples.
Deep-dive design docs go under `docs/` next to the topic-specific files
above, not into this stub.
