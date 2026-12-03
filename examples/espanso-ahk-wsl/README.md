# hopper Espanso + AutoHotkey Kit (WSL edition)

Use these match files and hotkeys once [Hopper works in a terminal](../../README.md#first-run).
For a single clipboard trigger, start with the [short guide](../../docs/espanso-ahk-integration.md).
Paths such as `espanso/ai.yml` below are relative to `examples/espanso-ahk-wsl/` in this checkout.

The files in this kit call `hopper`. Upgrade if your install only has `az-ai`.
Current archives also include the old command, and your settings stay in `~/.config/az-ai/`.

---

## 0. What's in this kit

### Core Hotkeys & Triggers

| File | Purpose |
|------|---------|
| `espanso/ai.yml`               | Espanso matches for **Option A** (Espanso runs inside WSL): `:ai`, `:aifix`, `:aiexp`, `:aitldr`, `:aic`, etc. |
| `espanso/ai-windows-to-wsl.yml`| Espanso matches for **Option B** (Espanso on Windows → `wsl.exe`). |
| `espanso/ai-macos.yml`         | Espanso matches for **Option C** (Espanso on macOS, native). |
| `ahk/hopper.ahk`                | AutoHotkey v2 script for global Windows hotkeys (Ctrl+Shift+A, Ctrl+Shift+E, etc.) → WSL. |
| `wsl-wrapper/hopper-wrap.sh`    | WSL launcher required by the supplied AutoHotkey script; optional for a direct `hopper` invocation. |

### Prompt Templates (NEW)

| File | Purpose |
|------|---------|
| `espanso/ai-prompts.yml`       | **Espanso triggers** for five canonical prompting templates (`:aiquestion`, `:aiarch`, `:aicode`, `:aidataworkflow`, `:aicost`). |
| `ahk/hopper-prompts.ahk`        | **AutoHotkey v2 hotkeys** for five canonical templates (Ctrl+Shift+Q, Ctrl+Shift+R, etc.). |
| `PROMPT-TEMPLATES-INTEGRATION.md` | **Setup guide** and reference for using the five prompting templates. |

### Documentation

| File | Purpose |
|------|---------|
| `docs/prompts/system-prompt-master.md` | Master system prompt (foundation for all hopper interactions). |
| `docs/prompts/task-templates.md` | Five canonical task templates (A–E) with output format specs and quick-start prompts. |

**Pick one Espanso option** (A, B, or C) for your platform. **AHK is independent** and complements A or B. **Prompt templates are optional** — use them if you want structured output for planning, architecture, code generation, data workflows, or cost analysis.

Use your configured Azure deployment for the first trigger; it does not need
a local GPU or container runtime. [NIM setup](../../docs/nim-setup.md) is optional.

---

## 1. One-time WSL prerequisites

All commands below run **inside WSL** (Ubuntu 24.04 assumed).

### 1.1 Install the Linux AOT binary

[Install Hopper](../../README.md#install) **inside WSL** and check `hopper --version --short`.
The Windows `hopper.exe` isn't the command used by this kit.

### 1.2 Set up credentials

Run `hopper --setup` in a WSL terminal and select `azure`. With the default config location
the wizard writes `~/.config/az-ai/env`, which Hopper reads even without a shell profile.
If you use a custom `XDG_CONFIG_HOME`, see [Prerequisites](../../docs/prerequisites.md).
Keep the key inside WSL; do not forward it via `WSLENV`. Existing environment variables win over the file.

### 1.3 Verify the happy path

```bash
echo "say hello in 3 words" | hopper --raw
# → should print ~3 words, no spinner, no trailing newline, exit 0
```

If that fails, **fix it before continuing** -- every path below depends on it.

### 1.4 Install the wrapper for AutoHotkey

The supplied AHK script calls `hopper-wrap` (or its old name `az-ai-wrap`) by name.
Install the wrapper inside WSL even when Hopper can already find its settings. For an
Espanso trigger that calls `hopper` directly, this step is optional.

```bash
sudo install -m 0755 wsl-wrapper/hopper-wrap.sh /usr/local/bin/hopper-wrap
sudo ln -sf hopper-wrap /usr/local/bin/az-ai-wrap   # existing AHK/Espanso configs keep working
# Smoke test:
echo "test" | /usr/local/bin/hopper-wrap --raw
```

### 1.5 Install a clipboard tool (Option A only)

WSL2 with WSLg ships Wayland; `wl-clipboard` is the most reliable:

```bash
sudo apt install -y wl-clipboard xclip
# Fallback chain used in ai.yml: wl-paste → xclip → powershell.exe Get-Clipboard
```

---

## 2. Option A -- Espanso runs **inside WSL** (Linux-native)

**Best for:** primary text work in Linux GUI apps, VS Code Remote-WSL, WSL
terminals, Linux browsers under WSLg.

### Install

```bash
curl -fsSL https://github.com/federico-terzi/espanso/releases/latest/download/espanso-debian-x11-amd64.deb \
  -o ~/espanso.deb
sudo apt install -y ~/espanso.deb
espanso service register
espanso start
```

### Drop in the match file

```bash
mkdir -p ~/.config/espanso/match
cp espanso/ai.yml ~/.config/espanso/match/ai.yml
espanso restart
```

### Smoke test

1. In any text field (WSL terminal, VS Code, Linux Firefox under WSLg) type:
   `:ai` → a form pops up → type `say hi` → submit → response pastes.
2. Copy any sentence with a typo, then type `:aifix` → corrected text replaces
   the trigger.

---

## 3. Option B -- Espanso on **Windows**, calls WSL

**Best for:** primary text work in Windows-native apps (Outlook, Teams, Edge,
Word, Notepad).

### Install Espanso for Windows

Download from <https://espanso.org/install/>, run the installer, then:

```powershell
espanso service register
espanso start
```

### Drop in the match file

```powershell
Copy-Item espanso\ai-windows-to-wsl.yml "$env:APPDATA\espanso\match\ai.yml"
espanso restart
```

### Smoke test

1. In Outlook / Teams / Notepad type `:ai` → form → `say hi` → response pastes.
2. Copy a sentence with a typo → type `:aifix` → corrected text pastes.

If the first call takes ~1 s longer than subsequent ones, that's the WSL2 VM
warming up -- this is expected.

---

## 4. Option C -- Espanso on **macOS** (native)

**Best for:** primary text work in macOS-native apps (Mail, Safari, Notes,
VS Code, Terminal, any Cocoa text field).

### Prerequisites

1. [Install the native binary](../../README.md#install).
2. Set up credentials in `~/.config/az-ai/env` (same as section 1.2, works on
   macOS too).
3. **Accessibility permission:** the first time a trigger fires, macOS will
   prompt you to grant Accessibility access. Go to:
   **System Settings → Privacy & Security → Accessibility → enable Espanso**.
   Without this, the "yada yada yada" placeholder will silently fail (but
   `hopper` itself will still work).

### Install Espanso for macOS

```bash
brew install espanso
espanso service register
espanso start
```

Or download from <https://espanso.org/install/>.

### Drop in the match file

```bash
mkdir -p ~/Library/Application\ Support/espanso/match
cp espanso/ai-macos.yml ~/Library/Application\ Support/espanso/match/ai.yml
espanso restart
```

### Placeholder UX

While `hopper` processes, the text **yada yada yada** appears at the cursor
so you know something is happening. Once the response arrives, the placeholder
is deleted via backspaces and replaced with the actual response. This uses
`osascript` (AppleScript) to simulate keystrokes -- hence the Accessibility
permission requirement.

### Smoke test

1. In any text field type `:ai` → a form pops up → type `say hi` → submit →
   "yada yada yada" appears briefly → response replaces it.
2. Copy any sentence with a typo, then type `:aifix` → placeholder → corrected
   text replaces it.

---

## 5. AutoHotkey v2 on Windows → WSL

Complements Espanso Option A or B (or stands alone).

### Install

1. Install **AutoHotkey v2** from <https://www.autohotkey.com/>. (**Not v1** --
   the script uses v2-only syntax.)
2. Install `hopper-wrap` inside WSL (section 1.4).
3. Double-click `ahk/hopper.ahk`, or drop a shortcut in `shell:startup` for
   auto-start on login.

### Hotkeys

| Hotkey         | Action                                                        |
|----------------|---------------------------------------------------------------|
| `Ctrl+Shift+A` | Prompt box → free-form query → paste at cursor.               |
| `Ctrl+Shift+E` | Explain currently selected text/code in 2-3 sentences.        |
| `Ctrl+Shift+G` | Grammar/spelling fix on selected text, replace in place.      |
| `Ctrl+Shift+S` | Summarize selected text in 2 sentences.                       |

### Smoke test

1. Select a sentence in Word with a typo → `Ctrl+Shift+G` → it rewrites.
2. Press `Ctrl+Shift+A` → type `capital of France?` → response pastes at cursor.

---

## 6. Troubleshooting

### 6.1 "endpoint/api key not found" when triggered, works in shell

`wsl.exe` starts a **non-login, non-interactive** shell; `~/.bashrc` may be
skipped. Two fixes:

1. **(v2.1.1+ recommended)** Put credentials in `~/.config/az-ai/env`
   (section 1.2). `hopper` auto-loads this file at startup regardless of shell
   context. A direct Espanso match needs no wrapper; the supplied AHK script
   still calls the wrapper by name.
2. **Legacy:** Use `hopper-wrap` (section 1.4) -- it sources `~/.bashrc`
   explicitly before forwarding args.

### 6.2 Env-var inheritance across WSL boundary

Do **not** rely on `WSLENV` for credentials; keep them inside WSL. If you
genuinely need a Windows env var visible inside WSL:

```powershell
setx WSLENV "SOME_VAR/u:$env:WSLENV"
```

(For Hopper credentials use the WSL setup in section 1.2 instead.)

### 6.3 Clipboard bridging

| Where you are | Read clipboard                  | Write clipboard                   |
|---------------|----------------------------------|------------------------------------|
| WSL (WSLg)    | `wl-paste` / `xclip -o`          | `wl-copy` / `xclip -selection c`   |
| WSL (any)     | `powershell.exe Get-Clipboard`   | `clip.exe`                          |
| Windows CMD   | `powershell -c Get-Clipboard`    | `clip`                              |
| macOS         | `pbpaste`                         | `pbcopy`                            |
| AHK v2        | `A_Clipboard`                    | `A_Clipboard := "text"`             |

`ai.yml` uses a fallback chain: `wl-paste → xclip → powershell.exe Get-Clipboard`.

### 6.4 CRLF / newline handling

PowerShell's `Get-Clipboard` emits **CRLF**. When piped into `hopper` that's
fine (the model tolerates it), but if the *output* goes back through a
Windows-aware tool you may see doubled newlines. `ai-windows-to-wsl.yml` pipes
clipboard via PowerShell and lets WSL strip CRs; if you see stray `^M` in
pasted output, add `| tr -d '\r'` at the end of the command.

### 6.5 Spinner / stats leaking into pasted text

Keep `--raw` and insert only stdout into the editor. If a match gives a
blank result, run its command in a terminal **without** stderr redirection
so you can see the error.

### 6.6 Input sanitization -- why stdin not args

Clipboard matches can pipe text to Hopper without inserting it into a command.
Prefer those for arbitrary or untrusted text. Some form matches substitute input
into shell text before the shell starts; a quoted heredoc is not an input boundary.
When adding a match, keep command text fixed and pass the input separately.

### 6.7 WSL binary lives on a Windows drive

For a WSL trigger, install the Linux binary on the Linux filesystem rather
than launching it from `/mnt/c`. The wrapper and `hopper` must both be on
the path visible to the caller.

### 6.8 Quick diagnostic checklist

```bash
# Inside WSL: confirm installation, then check credential presence without printing the key.
command -v hopper
hopper --doctor
```

```powershell
# From Windows PowerShell, after installing the wrapper: make one actual request.
"Say hello." | wsl.exe -e /usr/local/bin/hopper-wrap --raw
```

---

## 7. Decisions the operator should confirm

- **Option A vs B vs C.** Where do you do most of your text work? Linux-side →
  Option A (simplest). Windows-side apps → Option B. macOS → Option C.
- **Model choice.** Use a deployment your account can access. Measure a real
  trigger before switching models to reduce cost or latency.
- **Persona system (`:aic`).** The `:aic` trigger assumes you've run
  `hopper --squad-init` at some point and have a `reviewer` persona. If not,
  it falls back to a plain `--system` prompt automatically -- see the comment in
  `ai.yml`.
- **Hotkey collisions.** `Ctrl+Shift+S` is "Save As" in some apps. Remap in
  `ahk/hopper.ahk` if needed (e.g., to `Ctrl+Alt+S`).
