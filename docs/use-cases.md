# Hopper recipes

For your [first Azure reply](../README.md#first-run), configure the resource endpoint and key, and select the deployment by the name you gave it in Azure.
See [Azure setup and troubleshooting](prerequisites.md) for environment variables. Normal chat checks for the Azure endpoint and key even when the request goes to [GitHub Copilot](../README.md#github-copilot) or a [local model](README.md#run-a-model-on-your-machine).

## Extract a ticket ID for a script

In a POSIX shell, pipe the text to Hopper and pass the instruction separately:

```sh
printf '%s\n' 'Please track the fix in DOC-42.' |
  hopper --raw --system 'Return only the ticket ID.'
```

Example reply: `DOC-42`. `--raw` writes the reply to standard output without adding decoration or a trailing newline.

## Estimate a prompt without sending it

```sh
hopper --estimate --model gpt-4o-mini "Explain how a lighthouse lens works."
```

Look for `NO API CALL MADE`, followed by the estimated input tokens and cost. This needs no credentials and returns no model reply. See [budgeting model calls](cost-optimization.md).

## Save an image

Keep the Azure endpoint and key configured. Set `AZURE_IMAGE_MODEL` to the name of an image-capable deployment, not a text-only deployment. For Foundry, configure its endpoint and credentials and include that name in `AZURE_FOUNDRY_MODELS`.

```sh
hopper --image --output lighthouse.png "A lighthouse in fog, drawn in ink"
```

On success, Hopper saves `lighthouse.png` in the current directory and prints `lighthouse.png` on standard output. For clipboard and base64 output, see [image generation](../README.md#image-generation).

## Choose a guide

| I want to... | Start here |
|---|---|
| Pipe text or parse a reply as JSON | [Standard chat and output formats](use-cases-standard.md). |
| Let a model use just the tools I select | [Agent mode and tool selection](use-cases-agent.md). Choose a model that supports tool calls. |
| Retry a task until my test passes | [Ralph validation loops](use-cases-ralph-squad.md). Supply the test command with `--validate`. |
| Reuse a role with its own tools and history | [Squads and personas](persona-guide.md). Start in the project directory with `hopper --squad-init`. |
| Insert replies into another application | [Espanso and AutoHotkey](espanso-ahk-integration.md). Try your prompt in a terminal first. |
| Configure aliases or automate a pipeline | [Configuration reference](config-reference.md) and [pipeline recipes](use-cases-config-integration.md). |
| Use Git hooks, plugins, or Model Context Protocol (MCP) tool servers | [Git and agent integration recipes](use-cases-git-and-agent-interop.md). |

## What's new in v2?

For the original v2 changes, see the [v2 release notes](release-notes-v2.0.0.md#new-features) and [v1 migration guide](migration-v1-to-v2.md). For changes since then, read the [changelog](../CHANGELOG.md); `hopper --help` lists the flags in your installed binary.
