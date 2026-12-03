# Configuration reference

For your first reply, follow the [first run](../README.md#first-run) or
[Azure setup by environment](prerequisites.md). Once configured, you can
name deployments with aliases, choose a model, and route that model to a
different provider. These are separate decisions: an alias is not a route.
Hopper keeps the `az-ai` directory and `.azureopenai-cli.json` filename
for compatibility; they do not require a separate installation.

## Model aliases

Use the deployment name you actually assigned in Azure (here, `gpt-4o-mini`).
These commands edit or inspect local settings; none calls a provider:

```sh
hopper --set-model fast=gpt-4o-mini
hopper --config set default_model=fast
hopper --current-model
hopper --model fast --why-this-model
```

`--set-model alias=deployment` saves the mapping; it doesn't create a
deployment or switch the default after the first alias. `--current-model`
prints the saved `default_model` (here `fast`), not the effective model for
chat. With no saved default it prints a notice and exits 1, even if
`AZUREOPENAIMODEL` is set. Use `--model fast` for one invocation.

### File locations

The [sample JSON](examples/azureopenai-cli.sample.json) shows the `models`
map and `default_model`. `--config <path>` reads that file alone. Otherwise
Hopper reads `./.azureopenai-cli.json` before `~/.azureopenai-cli.json`;
it uses the first loadable file, not a merge. Changes go back to the
loaded file, or to the home file if none was loaded.

`--config list` lists stored keys (`api_key` is redacted);
`--config get models.fast` reads one alias. `--config show` prints a text summary;
`--config show --json` returns structured settings. Neither checks that a
deployment exists. `--config reset` **deletes** the selected config file.

### Request settings

The JSON file can store `defaults.temperature`, `defaults.max_tokens`,
`defaults.timeout_seconds` and `defaults.system_prompt`. Normal chat does
not apply these stored fields. For a setting that changes the request,
use a flag, or its environment variable when the flag is absent:

| Flag | Environment | Standard chat default |
|---|---|---|
| `--temperature` | `AZURE_TEMPERATURE` | `0.55` |
| `--max-tokens` | `AZURE_MAX_TOKENS` | `10000` |
| `--timeout` | `AZURE_TIMEOUT` | `120` seconds |
| `--system` | `SYSTEMPROMPT` | Built-in system prompt |

If a model rejects the temperature setting, Hopper retries once without
it. It remembers that model in `temperature-rejecting-models` beside the
prompt cache; removing the file lets later runs learn the setting again.

## Choosing a model

For normal chat, `--model` wins (aliases are expanded; other names are
literal). Next comes `AZUREOPENAIMODEL`, a comma-separated list of deployment
names. Hopper takes the first unless `--prefer` picks another. Two or more
entries also restrict model choice: an explicit model must be listed or
routed via `AZURE_FOUNDRY_MODELS` or `AZ_AI_COMPAT_MODELS`. With no Azure
list, Hopper uses the [profile selection](#profiles) if active, then the
saved `default_model`, then `gpt-4o-mini`.

`hopper --models` (also `--list-models`) shows configured aliases and local
Azure/Foundry settings; `--models --json` returns only the alias map.
`hopper models list` instead shows the **local registry**, not a live list
of models available to your account. Use `--why-this-model` to explain the
picker without credentials or a request; it doesn't check a profile or the
provider route. For example, in a POSIX shell:

```sh
AZUREOPENAIMODEL=gpt-4o,gpt-4o-mini hopper --prefer cost --why-this-model
```

`--prefer cost` ranks by `costTier` (`low`, `medium`, `high`), not by live
prices. Missing tiers sort last; ties keep list order. The seed has no `latencyTier`
(`fast`, `medium`, `slow`) or `qualityTier` (`premium`, `standard`, `basic`).
To rank by those axes, start with the [registry JSON](../azureopenai-cli/Registry/registry.json)
and add tiers to the entries named in your list. Save it as
`~/.config/az-ai/registry.json`: **this file replaces the seed**, so keep
every entry you still want. Without tier data the picker keeps list order.

For a dollar estimate instead of a tier, try `hopper --estimate --model gpt-4o-mini "Hello"`.
Add `--estimate-with-output 100` to include up to 100 output tokens. Use
the actual model ID, not a local alias. The estimator uses local prices
and approximate token counts, not a request or a quote.

## Profiles

Put named settings in `~/.config/az-ai/preferences.json`
(`$XDG_CONFIG_HOME/az-ai/preferences.json` when set on Unix;
`%APPDATA%\az-ai\preferences.json` on Windows). A minimal file is:

```json
{
  "schema": "1",
  "profiles": { "work": { "provider": "azure", "model": "gpt-4o-mini" } }
}
```

Select it with `--profile work` or `AZ_PROFILE=work`; the flag wins.
An unknown name passed to `--profile` is an error.
`hopper --profile work --config show` includes the source of each choice
under **Switch resolution**. The switch uses `--provider`, then `AZ_PROVIDER`,
then the profile's `provider`, then its [default provider rules](adr/ADR-011-default-provider-heuristic.md).
`AZ_MODEL` overrides the profile's `model`.
For normal chat the `AZUREOPENAIMODEL` pick still comes before this
switch-selected model. If the wizard set that list, use an explicit
`--model` to override it for one call. Neither a profile nor `--provider`
by itself changes the destination of a model.

## Env file format

Hopper probes for a project `.env` first. It also reads `~/.config/az-ai/env`
(`%USERPROFILE%\.config\az-ai\env` on native Windows) and fills only empty
or unset environment variables from it. The latter is the file to edit
for Espanso, AHK, or other processes that don't run your shell profile.
The wizard writes there on Unix with the default config location, but writes
under `$XDG_CONFIG_HOME` if set, or `%APPDATA%` on Windows; the reader does
not follow those alternate paths. See [Prerequisites](prerequisites.md)
for the process-environment alternative.

In the auto-loaded file, write one `KEY=value` per line. You can prefix
it with `export` and a space. Surrounding quotes are stripped; comments
starting with `#` go on their own lines. Hopper parses this as data: **don't source the
sectioned file**. Put global names before the first section header:

```ini
AZUREOPENAIMODEL=gpt-4o-mini
export AZURE_TIMEOUT="90"

[provider:openai]
# If storing the OpenAI credential here, the key name is API_KEY.
```

The recognized `[provider:NAME]` sections are `azure`, `openai`, `foundry`,
`groq`, `together`, `cloudflare`, and `copilot`. Inside one, Hopper uppercases
the key and adds `NAME_` unless it already starts with that prefix:

- `API_KEY` under `openai`, `groq`, or `together` sets `OPENAI_API_KEY`,
  `GROQ_API_KEY`, or `TOGETHER_API_KEY`. OpenAI also accepts `ORG_ID`.
- Cloudflare needs both `API_TOKEN` and `ACCOUNT_ID` (or their full
  `CLOUDFLARE_` names). For Copilot see [GitHub Copilot](#github-copilot).
- Keep `AZUREOPENAI*`, `AZURE_FOUNDRY_*`, and `AZ_AI_*` above all headers.
  For example, `KEY` under `foundry` would set `FOUNDRY_KEY`, not
  `AZURE_FOUNDRY_KEY`. Unknown sections are skipped with a warning
  (silent under `--raw` or `--json`).

## Provider routing

Normal chat checks for a configured Azure endpoint and key first. Once
it has a model ID, Hopper chooses the destination in this order:

1. **Foundry / GitHub Models:** if `AZURE_FOUNDRY_ENDPOINT` is set and
   the ID is in `AZURE_FOUNDRY_MODELS`, send it there. Use a trusted endpoint
   and set its `AZURE_FOUNDRY_KEY`; if absent Hopper uses the configured Azure key.
2. **OpenAI-compatible preset:** match the ID in `AZ_AI_COMPAT_MODELS`,
   a comma-separated list of `preset:model` pairs. With `OPENAI_API_KEY`
   supplied privately, for example, `AZ_AI_COMPAT_MODELS=openai:gpt-4o-mini`
   and `--model gpt-4o-mini` send chat to OpenAI. Other presets are `groq`,
   `together`, `cloudflare`, `copilot`, and `llamacpp`. A local llama.cpp
   server needs `AZ_AI_LOCAL_PROVIDERS=1`; `AZ_AI_LLAMACPP_ENDPOINT`
   overrides `http://localhost:8080/v1`.
3. **Azure OpenAI:** otherwise the ID is a deployment on `AZUREOPENAIENDPOINT`.

If a preset describes a model's features incorrectly, `AZ_AI_CAPABILITY_OVERRIDES`
accepts comma-separated `preset:model:capability=bool` entries (`true` or `false`)
for `tool_calls`, `streaming`, `vision`, and `json_mode`. This changes the
preset's description, not the route or the separate [registry capability check](adr/ADR-013-capability-gate.md).

Images use a separate choice: `AZURE_IMAGE_MODEL`, then the first
`AZURE_FOUNDRY_MODELS` entry, then the chat model. See
[image generation](../README.md#image-generation).

### GitHub Copilot

Hopper calls `https://api.githubcopilot.com` directly. No Copilot SDK or
Copilot CLI is needed. **Normal chat first checks for a configured Azure
endpoint and key** (`AZUREOPENAIENDPOINT` and `AZUREOPENAIAPI`, or their
stored equivalents). A GitHub credential alone won't pass this check;
see [Azure setup](prerequisites.md). The wizard doesn't offer Copilot.
The request to Copilot uses your GitHub credential, not your Azure key.

Hopper takes the first nonblank token in this order: `COPILOT_GITHUB_TOKEN`,
`GH_TOKEN`, `GITHUB_TOKEN`, then the result of `gh auth token`, which Hopper
captures internally. The GitHub CLI (`gh`) is optional: sign in with
`gh auth login` for the fallback, or supply a token via your secret manager.
`--doctor` checks only the primary token variable for this preset; it can
report a missing credential even when the fallback works.

Choose a model your Copilot account can access and map it to `copilot`.
`--provider copilot` alone doesn't do this. If the ID also matches a
configured Foundry route, Foundry wins. For one POSIX invocation:

```sh
AZ_AI_COMPAT_MODELS=copilot:gpt-6-luna hopper --model gpt-6-luna "Reply with OK."
```

In PowerShell, use the same window where you configured Azure. This
assignment sets the route list for that session:

```powershell
$env:AZ_AI_COMPAT_MODELS = 'copilot:gpt-6-luna'
hopper --model gpt-6-luna "Reply with OK."
```

To keep the route across sessions, create or edit the [auto-loaded env file](#env-file-format).
Put this line **before the first section header**, or add the pair to the
existing `AZ_AI_COMPAT_MODELS` line to keep your other routes:

```ini
AZ_AI_COMPAT_MODELS=copilot:gpt-6-luna
```

Then run `hopper --model gpt-6-luna "Reply with OK."` in either shell.
A nonempty process setting still wins over the file. If storing a token
in the private file, `GITHUB_TOKEN` inside `[provider:copilot]` becomes
`COPILOT_GITHUB_TOKEN`. Put `GH_TOKEN`, `GITHUB_TOKEN`, or `AZ_AI_COPILOT_ENDPOINT`
in the **unsectioned** block if you mean that exact variable.

Set `AZ_AI_COPILOT_ENDPOINT` only to a trusted Copilot host if your plan
uses another one (for example `https://api.business.githubcopilot.com`).
An explicit model ID wins over the adapter fallback `AZ_AI_COPILOT_MODEL`
(`gpt-6-luna` if unset); that variable does not create a route. Hopper
uses Responses for models such as `gpt-6-luna` and Chat Completions for
models such as `claude-haiku-5.5` automatically. On Responses, tool loops
resend their history instead of relying on a stored response ID.

For a routed Copilot model, `--estimate` uses a per-model price snapshot
(dated in the estimate). An unpriced model gets a `$?` note: zero in the
numeric fields does **not** mean free.

## WSL gotchas

Running the CLI from Linux on WSL2 while keeping the Windows host's
Azure credentials / espanso / AHK configs is the common setup. A few
ways this bites people:

### 1. `~` resolves to the Linux home, not Windows

When you run `hopper` inside WSL, `~/.azureopenai-cli.json` means
`/home/<you>/.azureopenai-cli.json` (Linux), **not**
`C:\Users\<you>\.azureopenai-cli.json` (Windows).

If you already have an aliases-only config on the Windows side, symlink it
(replace `<YourName>` with your Windows account folder):

```bash
# From inside WSL
ln -s "/mnt/c/Users/<YourName>/.azureopenai-cli.json" ~/.azureopenai-cli.json
```

Or copy it:

```bash
cp "/mnt/c/Users/<YourName>/.azureopenai-cli.json" ~/
```

If you run **both** `hopper` (Windows binary via espanso) and `hopper`
(Linux binary from WSL) from the same keyboard, keep the two files in
sync -- a symlink is the zero-maintenance option.

### 2. File permissions surprise on `/mnt/c/...`

On a Windows drive mounted under `/mnt/c`, the Windows ACL still applies;
don't rely on `chmod` alone to protect a private file there. In the WSL
home, Unix permissions apply. Keep the env file private on each host.

### 3. Line endings

Both the JSON reader and the env-file reader accept LF or CRLF. Edit
the file in place; it doesn't need to be passed through a shell.

### 4. Path precedence when `hopper` runs from `cmd.exe` inside WSL

A Windows Espanso trigger and a WSL terminal can start in different
working directories. To pin an existing project config across the
boundary, use `--config /path/to/cfg.json` explicitly.

### 5. Shared espanso triggers across Linux and Windows

Your Linux and Windows espanso configs may both call `hopper`. The
two hosts have independent config files. If you want identical
behavior, either:

- Keep an aliases-only config at `%USERPROFILE%\.azureopenai-cli.json`
  on Windows and symlink it into WSL (case 1 above), or
- Keep separate configs per host and accept the drift.

### 6. Environment variables cross the boundary, config files don't

If Windows forwards `AZUREOPENAIMODEL` into WSL (for example via
`WSLENV`), it overrides the saved default there. The config **file**
does not travel. Run `hopper --config show` in the same environment
as your trigger to inspect the model source without dumping credentials.

See the [Espanso + AHK integration guide](espanso-ahk-integration.md)
for native Windows and WSL examples.

---

## Troubleshooting

**`[WARNING] Config file '...' has invalid JSON: ...`**
> Your file has a syntax error. Check the reported position in your
> editor. Common culprits: trailing commas
> (not allowed in JSON), smart quotes pasted from a doc, unescaped
> backslashes in Windows paths inside `system_prompt`.

**`[WARNING] Permission denied reading config '...'`**
> The file exists but your user can't read it. On WSL this often
> happens with configs placed on `/mnt/c` that were created by the
> Windows side under a different ACL. Copy into `~/` (ext4) or run
> `sudo chown $USER ~/.azureopenai-cli.json` if it's a Linux file.

**`--current-model` says "No default model set."**
> No `default_model` was saved in the selected JSON file. If `fast`
> is one of your aliases, use `hopper --config set default_model=fast`.

**Alias resolves to itself (literal deployment)**
> If you pass `--model smart` but `smart` isn't in the `models`
> map, the CLI uses `smart` literally. A multi-model allowlist may
> reject it locally, or Azure may return `DeploymentNotFound`. Use
> `--models` to check the map, then assign the alias to a real deployment.

**Config writes silently disappear on Windows**
> Check that `%USERPROFILE%\.azureopenai-cli.json` isn't being
> created in a OneDrive-synced folder that renames on sync, or in a
> roaming profile that gets overwritten on logout. Point the CLI
> at a stable path via `--config <path>` if so.

---

## Security notes

- Supply `AZUREOPENAIENDPOINT` and `AZUREOPENAIAPI` via the environment
  or a private env file. Existing `.azureopenai-cli.json` files can
  contain `endpoint` and `api_key` as fallbacks. Don't put keys in a
  shared config, type them on a command line, or print either file.
- The wizard writes **plaintext**, not a keychain. On Unix keep the
  env file and backups owner-only (`0600`); on Windows restrict the
  file's ACL. Keep both out of version control.
- Keep secrets out of system prompts: prompts are sent to the model,
  and stored defaults are displayed by `--config show`.

---

## See also

- [Prerequisites](prerequisites.md) -- environment variables
- [Use cases: config integration](use-cases-config-integration.md)
- [Observability](observability.md) -- `--telemetry`, cost events
