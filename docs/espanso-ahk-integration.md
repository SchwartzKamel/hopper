# Text expansion with Espanso or AutoHotkey

Copy a sentence, type `:aifix` in a text field, and have Hopper insert the corrected sentence. The clipboard text goes to your configured model. Test with sample text, not a password, private message, or unreviewed code.

## Prerequisites

[Install Hopper and get a first answer](../README.md#first-run) **where the command will run**: inside WSL for a WSL trigger, or on the host for a native trigger. In that same environment, try:

```sh
hopper --raw "Correct the spelling of 'teh meeting'. Return only the corrected text."
```

`--raw` prints the answer without adding a trailing newline. If the command fails in a terminal, fix [model access or configuration](prerequisites.md#troubleshooting) before debugging the text expander.

## Espanso configuration

1. Run `espanso path` to find your config directory. Create `match/hopper.yml` inside it.
2. Paste the match below. It uses `xclip` on Linux/X11; for other platforms replace the `cmd` as shown below.
3. Run `espanso restart`. Copy **teh meeting**, then type `:aifix` in an empty editor. The replacement should read **the meeting**.

```yaml
matches:
  - trigger: ":aifix"
    replace: "{{output}}"
    vars:
      - name: output
        type: shell
        params:
          cmd: "xclip -selection clipboard -o | hopper --raw --system 'Fix spelling. Return only the corrected text.'"
```

| Environment | What to use |
|---|---|
| Linux / Wayland | Replace `xclip -selection clipboard -o` with `wl-paste --no-newline` (from `wl-clipboard`). |
| macOS | Replace it with `pbpaste`. |
| Native Windows | Set `shell: powershell` and use the `cmd` below. Make sure `hopper.exe` and its settings are visible to Espanso, not just to one terminal. |
| Windows apps, Hopper in WSL | Use the [Windows-to-WSL matches](../examples/espanso-ahk-wsl/espanso/ai-windows-to-wsl.yml). Configure the Linux binary and its credentials in the same WSL distribution. |

For native Windows, replace the `params` block with:

```yaml
params:
  shell: powershell
  cmd: |
    $OutputEncoding = [Console]::OutputEncoding = [Text.UTF8Encoding]::new()
    Get-Clipboard -Raw | hopper --raw --system 'Fix spelling. Return only the corrected text.'
```

Keep the command fixed and send free-form text through stdin. Don't paste clipboard contents or form values into shell command strings.

## AutoHotkey configuration

**Windows with WSL:** The [AutoHotkey v2 kit](../examples/espanso-ahk-wsl/README.md) includes the script and [WSL wrapper](../examples/espanso-ahk-wsl/wsl-wrapper/hopper-wrap.sh) it calls. Install the wrapper even if credentials already work. Launch [`hopper.ahk`](../examples/espanso-ahk-wsl/ahk/hopper.ahk) on Windows; select some text and press **Ctrl+Shift+G** to correct it, **Ctrl+Shift+E** to explain it, or **Ctrl+Shift+S** to summarize it.

**Native Windows, no WSL:** Here's a clipboard-only hotkey for [AutoHotkey v2](https://www.autohotkey.com/). Copy text, press **Ctrl+Shift+G**, then paste when ready. It replaces the clipboard only if Hopper succeeds. The command never includes the clipboard text itself.

```ahk
#Requires AutoHotkey v2.0
^+g:: {
    cmd := "$OutputEncoding = [Console]::OutputEncoding = [Text.UTF8Encoding]::new(); "
    cmd .= "$text = Get-Clipboard -Raw; if (![string]::IsNullOrWhiteSpace($text)) { "
    cmd .= "$reply = $text | hopper --raw --system 'Fix spelling. Return only the corrected text.'; "
    cmd .= "if ($LASTEXITCODE -eq 0) { Set-Clipboard -Value ($reply -join [Environment]::NewLine) } }"
    RunWait('powershell.exe -NoProfile -Command "' cmd '"', , 'Hide')
}
```

## Troubleshooting

| Symptom | First check |
|---|---|
| `hopper` not found | Run `command -v hopper` (Unix) or `Get-Command hopper` (PowerShell). Use the absolute executable path if the GUI has a different `PATH`. For WSL, check with `wsl.exe bash -lc "command -v hopper"` from Windows. |
| Works in a terminal, blank in the editor | Run the trigger's command in the same shell without stderr redirection. `hopper --version` only proves the binary starts. `hopper --doctor` checks configuration and DNS; a successful prompt checks access to the model. |
| Missing endpoint or key | On Linux/macOS/WSL, Hopper reads `~/.config/az-ai/env` even without a login shell. See [platform-specific setup](prerequisites.md). Restart a Windows GUI app after changing its user environment. Don't dump environment values into a log. |
| Extra blank line or `???` instead of non-ASCII text | Use `--raw`. In Windows PowerShell 5.1, set **both** UTF-8 encodings shown above: one for input piped to a native process, one for its output. See [Unicode and locales](i18n.md). |
| Slow response | Use the native binary, pick a faster configured model with `--model`, and cap the **reply** with `--max-tokens`. That cap doesn't limit how much clipboard text you send. |

## More triggers

The [platform kit](../examples/espanso-ahk-wsl/README.md) has complete match files, optional loading placeholders, and a hotkey reference. Use **one** match file for your platform, not all three. If you enable a placeholder, keep focus in the target field until the reply arrives; macOS simulated keystrokes need Accessibility permission.

For specialized workflows, see [prompt templates](../examples/espanso-ahk-wsl/PROMPT-TEMPLATES-INTEGRATION.md), the [trigger length cheatsheet](espanso-tier-cheatsheet.md), and [using a persona](persona-guide.md). A persona can enable tools and retain history; a plain `--system` prompt is enough for a spelling fix.
