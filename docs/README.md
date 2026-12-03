# Hopper documentation

[Install Hopper](../README.md#install), then [get your first answer from Azure](../README.md#first-run).
Already have a reply? [Pick a recipe](use-cases.md). Changing Hopper itself? [Start with the contributor guide](#contribute-to-hopper).

## Use Hopper

| I want to... | Where to go |
|---|---|
| Set up Azure or fix a failed request | [Azure settings and first-run errors](prerequisites.md); [key, quota, and network troubleshooting](incident-runbooks.md). |
| Choose a model or use my GitHub Copilot account | [Model settings and aliases](config-reference.md); [GitHub Copilot credentials and routing](../README.md#github-copilot). |
| Replace selected text in another app | [Espanso and AutoHotkey setup](espanso-ahk-integration.md). |
| Save a picture instead of a text reply | [Image generation](../README.md#image-generation). |
| Connect a Git hook, coding agent, or tool server | [Git and Model Context Protocol (MCP) recipes](use-cases-git-and-agent-interop.md); [worked examples with other agents](agent-ecosystem-field-guide.md). |
| Compare prompts or budget model calls | [Run a prompt evaluation](prompts/eval-harness.md); [estimate and manage costs](cost-optimization.md). |
| Use a screen reader or work in another language | [Accessible terminal output](accessibility.md); [Unicode and locales](i18n.md). |
| Check what Hopper records or report a vulnerability | [Telemetry policy](telemetry.md); [security policy and private reporting](../SECURITY.md). |
| Verify a download or upgrade an installation | [Verify a release](verifying-releases.md); [release history](../CHANGELOG.md); [upgrade from v1](migration-v1-to-v2.md). |

### Run a model on your machine

For the server itself, see [getting a reply from Ollama](onboarding/local-providers.md) or [NVIDIA NIM setup](nim-setup.md#prerequisites) for a Blackwell graphics card under Windows Subsystem for Linux 2.
Starting a server does not select it in Hopper. [Route the model](../README.md#choosing-a-provider-and-model) to the local endpoint and opt in to loopback connections with `AZ_AI_LOCAL_PROVIDERS=1`.
Normal chat still checks for a configured Azure endpoint and key before it chooses a provider.

## Contribute to Hopper

[Build and test from source](onboarding.md). [Contributing](../CONTRIBUTING.md) covers the pull request workflow; the [glossary](glossary.md) explains project terms such as Ralph and Squad.

| I want to... | Where to go |
|---|---|
| Understand a design or propose a change | [Architecture](../ARCHITECTURE.md), [architecture decision records](adr/README.md), and [feature proposals](proposals/README.md). |
| Write a test or investigate a slowdown | [Testing guide](testing/README.md), [benchmark workflow](perf/bench-workflow.md), and [performance baselines](perf/index.md). |
| Change prompts or document a model's limits | [Prompt library](prompts/README.md) and [model cards](model-cards/README.md). |
| Review security or diagnose a release incident | [Security reviews](security/index.md), [observability](observability.md), and [how to roll back a Hopper image](release/ghcr-tag-lifecycle.md#pin-or-roll-back-a-deployment). The [v2.0.0 operations runbook](ops/v2-sre-runbook.md) is historical. |
| Package and publish a build | [Distribution guides](distribution/README.md), [pre-release checklist](release/pre-release-checklist.md), and [release runbook](runbooks/release-runbook.md). |
| Update docs or release notes | [Change process](process/README.md), [ASCII check](../.github/skills/ascii-validation.md), and [changelog style](CHANGELOG-style-guide.md). Link new guides from the task they serve. |
| Find out how project agents work | [Agent roles](../AGENTS.md), [shared procedures](../.github/skills/), and [episode reports](exec-reports/README.md). |

For a launch, see the [launch playbooks](launch/README.md) and [demo scripts](demos/README.md).
For policy or past reviews, see [responsible use](ethics/responsible-use.md), [licensing](legal/license-audit.md), and the [audit archive](audits/).
