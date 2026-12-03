# Prerequisites for an Azure chat

Start with the [release install](../README.md#install). If you extracted an
archive and did not add it to `PATH`, stay in the extracted folder and use
`.\hopper.exe` in PowerShell or `./hopper` on Unix wherever you see `hopper`.
`hopper --version --short` and `hopper --help` need no credentials.

For the usual setup wizard, follow [First run](../README.md#first-run). Use
the steps below for native Windows, a custom Unix config directory, or if you
do not want the wizard to save your key.

For your first answer, get these values from the **same Azure OpenAI resource**:

| Environment variable | What to use |
|---|---|
| `AZUREOPENAIENDPOINT` | The HTTPS URL from **Keys and Endpoint** in the Azure portal, e.g. `https://your-resource.openai.azure.com/`. No API path, query, or key in the URL. |
| `AZUREOPENAIAPI` | A current API key from **Keys and Endpoint**. The variable ends in `API`, not `KEY`. Treat the value like a password. |
| `AZUREOPENAIMODEL` | The **deployment name** from your resource's deployments, e.g. `my-chat`. Set it explicitly; a built-in default is not a lookup of what you deployed. |

Normal chat checks for the Azure endpoint and key *before* selecting a
provider. A [GitHub Copilot route](../README.md#github-copilot) uses a separate
GitHub credential for the request; it does not skip that startup check.

## Quick setup

In a private, interactive terminal, use **one** block below. Replace the sample
endpoint and deployment. Paste your key **only at the hidden prompt**, never in
a command. These settings last for this shell and are passed to programs it
starts; they are not saved for the next terminal. In continuous integration
(CI), inject the variables from the job's secret store instead of prompting.

### Native Windows PowerShell

In Windows PowerShell 5.1 or PowerShell 7, the key is read with input masked:

```powershell
$env:AZUREOPENAIENDPOINT = 'https://your-resource.openai.azure.com/'
$env:AZUREOPENAIMODEL = 'my-chat'
$env:AZUREOPENAIAPI = [System.Net.NetworkCredential]::new('', (Read-Host 'Azure API key' -AsSecureString)).Password
```

### POSIX shell

Use a Unix-style shell (`sh`, Bash, or Zsh) on Linux, macOS, or Windows
Subsystem for Linux (WSL). Run this in the terminal where you will run Hopper:

```sh
set +x
export AZUREOPENAIENDPOINT='https://your-resource.openai.azure.com/'
export AZUREOPENAIMODEL='my-chat'
if stty -echo; then
    printf 'Azure API key (hidden): '
    IFS= read -r AZUREOPENAIAPI
    stty echo
    printf '\n'
    export AZUREOPENAIAPI
fi
```

If you cancel at the prompt and typing stays invisible, type `stty echo` and
press Enter.

### Check and ask in the same terminal

1. Run `hopper --doctor`. Look for an `azure` row with DNS (host name lookup)
   OK, a credential present, and at least one configured model. It prints the
   endpoint, **not the key**. It makes no authenticated request: it cannot
   verify that the key works, the deployment exists, or you have quota. Read
   the output: **no providers configured** also returns exit code 0.
2. Run `hopper --raw "Say hello in five words."` for a live answer. This uses
   your Azure deployment and may incur charges.

When finished, close this shell. To clear just the key from the current shell,
use `$env:AZUREOPENAIAPI = $null` in PowerShell or `unset AZUREOPENAIAPI` on Unix.
Neither action deletes a key previously saved by the wizard.

## Where the wizard saves your key

`hopper --setup` hides the key as you type but writes a **plaintext** `env`
file. It tries to restrict the file to its owner on Unix (mode `0600`);
on Windows it relies on the folder's existing access rules. If the wizard
backs up a changed file, its `env.bak.*` backup contains the old values too.

| Where you run Hopper | Wizard writes | At startup Hopper looks for the wizard-format file at |
|---|---|---|
| Linux, macOS, WSL (default) | `~/.config/az-ai/env` | `~/.config/az-ai/env` |
| Unix with a custom `XDG_CONFIG_HOME` | `$XDG_CONFIG_HOME/az-ai/env` | `~/.config/az-ai/env` |
| Native Windows | `%APPDATA%\az-ai\env` | `%USERPROFILE%\.config\az-ai\env` |

On native Windows or with a custom Unix config directory, chat can miss the
file the wizard just wrote. Use [the same-session steps](#quick-setup); do not
print or execute the saved file. It can contain `[provider:...]` sections, not
just shell commands. Nonempty environment variables take precedence over
values from the auto-loaded `env` file.

The built-in wizard does **not** use macOS Keychain, Linux libsecret, or
Windows Data Protection API (DPAPI). The optional **source-tree helpers** are
different: the [Unix script](../scripts/setup-secrets.sh) offers a plaintext or
GnuPG-encrypted file; the [Windows script](../scripts/setup-secrets.ps1) offers
persistent user variables (not encrypted) or a DPAPI-encrypted file. The
encrypted options rely on shell startup hooks to supply the variables. None
of these scripts is required for a release install.

## Multi-model deployments

If you deployed `my-chat` and `my-small-chat`, set `AZUREOPENAIMODEL` to
`my-chat,my-small-chat`. The first is the default without an override. Use
`hopper --model my-small-chat "Reply with OK."` to pick the second for one
call. See the [configuration reference](config-reference.md) for aliases and
other provider routes.

## Troubleshooting

- **`environment variable not set` for `AZUREOPENAIENDPOINT` or `AZUREOPENAIAPI`:**
  this is a local startup error, not a rejected key. Check spelling and run
  `hopper --doctor` in the same terminal. If you used the wizard, check
  [where it saved the file](#where-the-wizard-saves-your-key) and that you
  chose `azure`. On a clean install, Enter at `Pick [openai]:` selects OpenAI,
  not Azure.
- **HTTP 401 Unauthorized:** the service rejected a credential. For Azure,
  check that the endpoint and current key belong to the same resource. Use
  the [401 runbook](incident-runbooks.md#runbook-1-401-auth-failure); do not
  dump your environment into a support log.
- **HTTP 404 DeploymentNotFound:** compare `AZUREOPENAIMODEL` with the
  deployment name on that resource, not the model name in the catalog.
