# Use Cases: Configuration, Integration & Security

> Recipes for configuring Hopper, using it in other programs, and checking its safety limits.

---

## Table of Contents

1. [Configuration Management](#configuration-management)
   - [--config show](#1---config-show)
   - [--models / --list-models](#2---models----list-models)
   - [Save a model alias](#3-save-a-model-alias)
   - [--current-model](#4---current-model)
   - [User Config File](#5-user-config-file-azureopenai-clijson)
   - [Environment Variable Precedence](#6-environment-variable-precedence)
   - [Settings outside a login shell](#7-settings-outside-a-login-shell)
2. [Integration Features](#integration-features)
   - [Espanso Text Expansion](#8-espanso-text-expansion)
   - [AutoHotKey Integration](#9-autohotkey-integration)
   - [Pipeline Integration](#10-pipeline-integration)
3. [Help & Versioning](#help--versioning)
   - [--help / -h](#11---help---h)
   - [--version / -v](#12---version---v)
4. [Security Features](#security-features)
   - [Shell Command Sandboxing](#13-shell-command-sandboxing)
   - [File Access Sandboxing](#14-file-access-sandboxing)
   - [SSRF Protection](#15-ssrf-protection)
   - [Input Validation](#16-input-validation)
   - [Docker Security](#17-docker-security)

---

## Prerequisites

For recipes that send a prompt, first [configure Azure and get a reply](../README.md#first-run).
The configuration commands below can be tried without credentials or a model call.

---

## Configuration Management

### 1. --config show

To find out which files Hopper loaded, run this from the same directory
as the command you are diagnosing:

```bash
hopper --config show
```

Read the `source` line for the aliases file and the `Preferences file`
line for profiles. This is a local settings summary, not an auth test.

---

### 2. --models / --list-models

See your configured aliases, the Azure model list, and Foundry settings:

```bash
hopper --models
```

For a script, `hopper --models --json` returns just the alias map.
To inspect Hopper's model registry instead, run `hopper models list`.
Neither lists what your provider account is entitled to use.

---

### 3. Save a model alias

Give a deployment a short name and make it your saved default. Substitute
your own deployment name on the right of `=`:

```bash
hopper --set-model fast=gpt-4o-mini
hopper --config set default_model=fast
hopper --model fast --why-this-model
```

The last command shows which ID `fast` resolves to. To use it for an
actual request, pass `--model fast` with your prompt; registering the
alias does not create the deployment.

---

### 4. --current-model

Read back the saved default after the previous recipe:

```bash
hopper --current-model
```

This prints just `fast`. If no `default_model` is saved, the exit code is `1`.
It does not report a model chosen from the environment.

---

### 5. User Config File (~/.azureopenai-cli.json)

If an alias works in your home directory but not inside a project, run
`hopper --models` in both places and compare the `Config file` paths.
Files are selected, not merged. Inspect one alias with
`hopper --config get models.fast` rather than printing the whole file. See
[file locations](config-reference.md#file-locations) for the lookup order.

---

### 6. Environment Variable Precedence

Compare these two local decisions in a POSIX shell:

```sh
AZUREOPENAIMODEL=gpt-4o,gpt-4o-mini hopper --why-this-model
AZUREOPENAIMODEL=gpt-4o,gpt-4o-mini hopper --model fast --why-this-model
```

The first picks the head of the list, even if `fast` is your saved
default. The second uses the alias you explicitly named. For tier-based
choices see [choosing a model](config-reference.md#choosing-a-model);
for named work settings see [profiles](config-reference.md#profiles).

---

### 7. Settings outside a login shell

If Hopper works in a terminal but not from a text expander, put the
settings in the [auto-loaded env file](config-reference.md#env-file-format)
for the user running the trigger. Hopper reads it itself; don't execute
it as a shell script. For a non-Azure model, configure its
[route](config-reference.md#provider-routing), not just an alias. For
Copilot use the [token and route example](config-reference.md#github-copilot).

---

## Integration Features

### 8. Espanso Text Expansion

[Espanso](https://espanso.org) is a cross-platform text expander. Type a trigger phrase to get AI-generated text back in place. **Use `--raw`** for text expansion so only the reply goes to stdout, without an added newline.

**Config file locations:**

| OS | Path |
|----|------|
| Linux | `~/.config/espanso/match/ai.yml` |
| macOS | `~/.config/espanso/match/ai.yml` |
| Windows | `%APPDATA%\espanso\match\ai.yml` |

#### Trigger 1: Grammar Fix (`:aifix`)

Copy text to the clipboard and type `:aifix`; corrected text replaces the trigger.

**Linux:**

```yaml
# ~/.config/espanso/match/ai.yml
matches:
  - trigger: ":aifix"
    replace: "{{output}}"
    vars:
      - name: output
        type: shell
        params:
          cmd: "xclip -selection clipboard -o | hopper --raw --temperature 0.3 --system 'Fix grammar and spelling. Output ONLY the corrected text, nothing else.'"
```

**macOS:**

```yaml
matches:
  - trigger: ":aifix"
    replace: "{{output}}"
    vars:
      - name: output
        type: shell
        params:
          cmd: "pbpaste | hopper --raw --temperature 0.3 --system 'Fix grammar and spelling. Output ONLY the corrected text, nothing else.'"
```

**Windows:** Use the [PowerShell match](espanso-ahk-integration.md#espanso-configuration);
it sets the encoding for both sides of the pipe.

#### Trigger 2: Professional Email Rewrite (`:aiemail`)

Copy a rough draft and type `:aiemail` for a polished version.

```yaml
  - trigger: ":aiemail"
    replace: "{{output}}"
    vars:
      - name: output
        type: shell
        params:
          cmd: "xclip -selection clipboard -o | hopper --raw --system 'Rewrite this as a professional email. Keep the same meaning and tone but make it polished and well-structured. Output ONLY the email text, nothing else.'"
```

#### Trigger 3: Code Explanation (`:aiexplain`)

Copy a code snippet and type `:aiexplain` for a brief technical explanation.

```yaml
  - trigger: ":aiexplain"
    replace: "{{output}}"
    vars:
      - name: output
        type: shell
        params:
          cmd: "xclip -selection clipboard -o | hopper --raw --max-tokens 200 --system 'Explain this code briefly in 2-3 sentences. Be precise and technical. Output ONLY the explanation.'"
```

#### Trigger 4: Summarization (`:aisum`)

Copy text and type `:aisum` for a 1-2 sentence summary.

```yaml
  - trigger: ":aisum"
    replace: "{{output}}"
    vars:
      - name: output
        type: shell
        params:
          cmd: "xclip -selection clipboard -o | hopper --raw --max-tokens 150 --system 'Summarize in 1-2 sentences. Be concise. Output ONLY the summary.'"
```

#### Trigger 5: Translation to English (`:aien`)

Copy text and type `:aien` for an English translation.

```yaml
  - trigger: ":aien"
    replace: "{{output}}"
    vars:
      - name: output
        type: shell
        params:
          cmd: "xclip -selection clipboard -o | hopper --raw --system 'Translate the following to English. Output ONLY the translation, nothing else.'"
```

#### Trigger 6: Commit Message from Diff (`:aicommit`)

Copy a git diff and type `:aicommit` for a conventional commit message.

```yaml
  - trigger: ":aicommit"
    replace: "{{output}}"
    vars:
      - name: output
        type: shell
        params:
          cmd: "xclip -selection clipboard -o | hopper --raw --max-tokens 100 --temperature 0.3 --system 'Write a concise conventional commit message for this diff. Format: type(scope): description. Output ONLY the commit message, no explanation.'"
```

#### Free-form prompts

Keep free-form input out of the shell command string. Copy the question
and send it through stdin using the
[clipboard pattern](espanso-ahk-integration.md#espanso-configuration).

#### Performance Tips for Espanso

- **Always use `--raw`** -- prevents spinner/stats artifacts in pasted text
- **Cap `--max-tokens`** -- shorter responses complete faster (150 for summaries, 200 for explanations)
- **Use `--temperature 0.3`** for less variation on models that accept it; output is not guaranteed to be identical
- **End system prompts with "Output ONLY..."** -- prevents chatty preamble from the model
- **Use `--model`** to try a smaller configured deployment for spelling fixes and compare the time to a reply

---

### 9. AutoHotKey Integration

[AutoHotkey v2](https://www.autohotkey.com/) provides global hotkeys on
Windows. Use the [native Windows clipboard hotkey or the WSL setup](espanso-ahk-integration.md#autohotkey-configuration).
Both keep the command fixed and send the user's text to Hopper on stdin.

---

### 10. Pipeline Integration

`hopper` reads stdin and accepts pipe input natively. Combine it with any CLI tool.

#### Summarize Git Changes

```bash
git diff HEAD~3 | hopper --raw --system "Summarize these code changes in 3 bullet points"
```

#### Generate a Commit Message from Staged Changes

```bash
git diff --cached | hopper --raw --temperature 0.3 --max-tokens 100 \
  --system "Write a conventional commit message for this diff. Format: type(scope): description"
```

#### Parse an API Response

```bash
curl -s https://api.github.com/repos/dotnet/runtime/releases/latest \
  | hopper --raw --system "Parse this JSON response. What version was released and when?"
```

#### Diagnose a Log File

```bash
cat /var/log/app/error.log | hopper --raw --system "What's wrong? Identify the root cause and suggest a fix."
```

#### Structured JSON Output for Scripting

```bash
hopper --json "List 3 benefits of Docker" | jq '.response'
```

#### Chain Multiple Tools

```bash
# Find TODO comments and get a prioritized summary
grep -rn "TODO" src/ | hopper --raw --system "Prioritize these TODOs by severity. List the top 3."
```

```bash
# Review a specific file
cat src/auth/login.cs | hopper --raw --system "Review this code for security issues"
```

#### Pipeline Scripting Pattern

```bash
#!/bin/bash
# review-pr.sh -- AI-assisted PR review
branch="${1:-HEAD}"

echo "## Code Changes"
git diff main..."$branch" | hopper --raw --system "Review this diff for bugs and security issues. Be concise."

echo ""
echo "## Commit Summary"
git log main..."$branch" --oneline | hopper --raw --system "Summarize these commits in one paragraph."
```

---

## Help & Versioning

### 11. --help / -h

Read the flag list for the version you have installed. No credentials
or model call are required.

```bash
hopper --help
```

For a worked example rather than a flag list, see [recipes by mode](use-cases.md).

---

### 12. --version / -v

Use `hopper --version` for the banner or `--short` for just the version
number in a script:

```bash
version=$(hopper --version --short)
```

---

## Security Features

The CLI implements defense-in-depth security across all tool-use surfaces. These protections activate in **agent mode** (`--agent`) when the model can call tools autonomously.

### 13. Shell Command Sandboxing

When the model uses the `shell_exec` tool, commands are filtered through multiple security layers.

#### Blocked Commands

The following commands are **always blocked** -- they can destroy data or escalate privileges:

| Command | Category | Why Blocked |
|---------|----------|-------------|
| `rm`, `rmdir`, `del` | Destructive | Delete files/directories |
| `dd` | Destructive | Raw disk write -- can overwrite entire drives |
| `mkfs`, `fdisk`, `format` | Destructive | Filesystem creation/partitioning -- wipes disks |
| `shutdown`, `reboot`, `halt`, `poweroff` | System | Shuts down the host machine |
| `kill`, `killall`, `pkill` | Process | Terminate arbitrary processes |
| `sudo`, `su` | Privilege escalation | Gain root access |
| `passwd` | Privilege escalation | Change user passwords |
| `crontab` | Persistence | Schedule recurring commands (could create backdoors) |
| `vi`, `vim`, `nano` | Interactive | Block interactive editors that hang the process |
| `nc`, `ncat`, `netcat` | Network | Open raw network connections (reverse shells) |
| `wget` | Network | Download arbitrary files (use `curl` via the web_fetch tool instead) |

**Example -- blocked direct command:**

```bash
# In agent mode, if the model tries:
#   shell_exec: { "command": "rm -rf /tmp/data" }
# Response: "Error: command 'rm' is blocked for safety."
```

#### Pipe Chain Blocking

Every segment of a pipe chain is checked. A blocked command anywhere in the chain is denied:

```bash
# Model tries to hide rm behind a pipe:
#   shell_exec: { "command": "find . -name '*.log' | xargs rm" }
# Response: "Error: command 'rm' is blocked for safety."

# Also blocked across semicolons and &&:
#   shell_exec: { "command": "echo hello; rm -rf /" }
# Response: "Error: command 'rm' is blocked for safety."
```

#### Shell Substitution Blocking

`$()` and backtick substitution are blocked to prevent filter bypass:

```bash
# Model tries to hide a command inside substitution:
#   shell_exec: { "command": "$(echo rm) -rf /" }
# Response: "Error: shell substitution ($() and backticks) is blocked for safety."

#   shell_exec: { "command": "`echo rm` -rf /" }
# Response: "Error: shell substitution ($() and backticks) is blocked for safety."
```

#### eval/exec and Process Substitution Blocking

`eval`, `exec`, and process substitution (`<(...)`, `>(...)`) are all rejected with the same error message: **"Error: process substitution and eval/exec are blocked for safety."**

| Input | Behavior | Error |
|-------|----------|-------|
| `eval 'rm -rf /'` | Rejected | `Error: process substitution and eval/exec are blocked for safety.` |
| `exec rm -rf /` | Rejected | `Error: process substitution and eval/exec are blocked for safety.` |
| `cat <(rm -rf /)` | Rejected | `Error: process substitution and eval/exec are blocked for safety.` |

#### Additional Shell Protections

- **10-second timeout**: Long-running commands are killed after 10 seconds
- **64 KB output cap**: Prevents memory exhaustion from infinite output (`yes`, `/dev/urandom`)
- **stdin closed immediately**: Prevents interactive commands from hanging

---

### 14. File Access Sandboxing

The `read_file` tool blocks access to sensitive system files.

#### Blocked Paths

| Path | Why Blocked |
|------|-------------|
| `/etc/shadow` | Password hashes -- could enable offline cracking |
| `/etc/passwd` | User account information |
| `/etc/sudoers` | Privilege escalation configuration |
| `/etc/hosts` | Network configuration -- could reveal internal hostnames |
| `/root/.ssh` | SSH private keys -- could enable remote access |
| `/proc/self/environ` | Process environment variables -- contains API keys |
| `/proc/self/cmdline` | Command line arguments -- may contain secrets |

**Example -- blocked file access:**

```bash
# In agent mode, if the model tries:
#   read_file: { "path": "/etc/shadow" }
# Response: "Error: access to '/etc/shadow' is blocked for security."

#   read_file: { "path": "/root/.ssh/id_rsa" }
# Response: "Error: access to '/root/.ssh/id_rsa' is blocked for security."
```

#### Symlink Resolution

The tool resolves symlinks before checking the blocked list, preventing bypass via symbolic links:

```bash
# Even if a symlink points to a blocked path:
#   ln -s /etc/shadow /tmp/totally-safe.txt
#   read_file: { "path": "/tmp/totally-safe.txt" }
# Response: "Error: access to '/tmp/totally-safe.txt' is blocked for security (symlink target is restricted)."
```

#### File Size Limit

Files larger than **256 KB** are rejected to prevent memory exhaustion:

```bash
# read_file: { "path": "/var/log/huge-app.log" }
# Response: "Error: file too large (5,242,880 bytes, max 262,144)."
```

---

### 15. SSRF Protection

**The attack:** In agent mode, a malicious prompt could instruct the model to fetch `http://169.254.169.254/latest/meta-data/` -- the cloud metadata endpoint that returns IAM credentials, instance identity, and other secrets. This is a Server-Side Request Forgery (SSRF) attack.

The `web_fetch` tool has three layers of SSRF protection:

#### Layer 1: HTTPS Only

```bash
# HTTP is rejected:
#   web_fetch: { "url": "http://169.254.169.254/metadata" }
# Response: "Error: only HTTPS URLs are allowed."

# Non-HTTPS schemes also blocked:
#   web_fetch: { "url": "ftp://internal.corp/data" }
# Response: "Error: only HTTPS URLs are allowed."
```

#### Layer 2: Private IP Blocking (Pre-Request DNS Resolution)

Before making any request, the tool resolves the hostname and blocks private/internal IPs:

```bash
# Cloud metadata endpoints:
#   web_fetch: { "url": "https://169.254.169.254/..." }
# Response: "Error: access to private/loopback addresses is blocked for security."

# Internal network:
#   web_fetch: { "url": "https://192.168.1.100/admin" }
# Response: "Error: access to private/loopback addresses is blocked for security."

# Localhost:
#   web_fetch: { "url": "https://127.0.0.1:8080/secret" }
# Response: "Error: access to private/loopback addresses is blocked for security."
```

**Blocked IP ranges:**

| Range | Type |
|-------|------|
| `127.0.0.0/8` | Loopback |
| `10.0.0.0/8` | RFC 1918 private |
| `172.16.0.0/12` | RFC 1918 private |
| `192.168.0.0/16` | RFC 1918 private |
| `169.254.0.0/16` | Link-local (cloud metadata) |
| `fd00::/8` | IPv6 unique local |
| `fe80::/10` | IPv6 link-local |
| `::1` | IPv6 loopback |

#### Layer 3: Post-Redirect Validation

After following redirects (max 3), the final URL is re-validated:

```bash
# A public URL that redirects to an internal IP:
#   web_fetch: { "url": "https://evil.com/redirect-to-metadata" }
#   (evil.com redirects to http://169.254.169.254/...)
# Response: "Error: redirect to non-HTTPS URL is blocked for security."

# Or redirects to a private IP over HTTPS:
# Response: "Error: redirect to private/loopback address is blocked for security."
```

#### Additional Web Protections

- **10-second timeout**: Prevents slow-loris attacks
- **128 KB response cap**: Prevents memory exhaustion
- **Max 3 redirects**: Limits redirect chains

---

### 16. Input Validation

The CLI validates all inputs to prevent abuse and excessive API costs.

#### Stdin Size Limit (1 MB)

```bash
# Piping a file larger than 1 MB:
dd if=/dev/zero bs=1048577 count=1 2>/dev/null | hopper "analyze this"
# Error: stdin input exceeds 1 MB limit.
```

#### Temperature Range (0.0 - 2.0)

```bash
# Temperature out of range:
hopper --temperature 3.0 "hello"
# [ERROR] --temperature must be between 0.0 and 2.0
```

#### Max Tokens Must Be Positive

```bash
# Rejected locally; a valid positive cap must also fit the model.
hopper --max-tokens 0 "hello"
# [ERROR] --max-tokens must be a positive integer
```

#### Max Rounds Range (1 - 20)

```bash
# Agent mode round limit:
hopper --agent --max-rounds 25 "do something"
# [ERROR] --max-rounds requires an integer 1-20
```

---

### 17. Docker Security

The Dockerfile implements container security best practices.

#### Non-Root Execution

The container runs as `appuser`, not root:

```dockerfile
# From the Dockerfile:
RUN addgroup --system appgroup \
 && adduser --system --ingroup appgroup appuser
# ...
USER appuser
```

Even if the model's shell_exec tool were somehow exploited, the damage is limited to the unprivileged user's scope.

#### Credentials via Environment Only

Pass a private `NAME=value` file as in the
[container example](../README.md#container-image), not the wizard's
sectioned file. Or forward variables already present in the environment
without putting their values on the command line:

```bash
docker run --rm -e AZUREOPENAIENDPOINT -e AZUREOPENAIAPI -e AZUREOPENAIMODEL \
  ghcr.io/schwartzkamel/hopper:latest "What is Docker?"
```

#### Minimal Attack Surface

The runtime image is Alpine-based (`runtime-deps:10.0-alpine`), which has:

- No shell beyond what's needed
- No package managers in the final image
- Minimal OS libraries

#### Full Recommended Docker Run Command

```bash
docker run --rm \
  --read-only \
  --tmpfs /tmp:noexec,nosuid,size=64m \
  --env-file .env \
  --memory 256m \
  --cpus 0.5 \
  --security-opt no-new-privileges:true \
  ghcr.io/schwartzkamel/hopper:latest "Your prompt here"
```

| Flag | Purpose |
|------|---------|
| `--rm` | Remove container after exit |
| `--read-only` | Filesystem is read-only |
| `--tmpfs /tmp:noexec,nosuid` | Writable tmp with no-exec |
| `--env-file .env` | Inject credentials at runtime |
| `--memory 256m` | Cap memory usage |
| `--cpus 0.5` | Cap CPU usage |
| `--security-opt no-new-privileges:true` | Prevent privilege escalation inside container |
