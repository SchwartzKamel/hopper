# Onboarding: your first answer or your first source change

## The first 60 minutes

**Want to use Hopper? Install the release.** You do not need a checkout,
.NET, Docker, or Make.

1. Follow [Install](../README.md#install) for your operating system, then run
   `hopper --version --short`. A version number means the executable runs; no
   account or key is needed. If you extracted an archive, use `./hopper` or
   `.\hopper.exe` from that folder unless you added it to `PATH`.
2. Follow [First run](../README.md#first-run) for an Azure reply. Have your
   Azure OpenAI resource's endpoint, key, and deployment name ready. The
   built-in wizard saves the key in plaintext. For native PowerShell, a custom
   Unix config directory, or no saved key, use the [same-session setup](prerequisites.md#quick-setup)
   instead. Success is a model reply in that terminal, not just a version number.

Only have a GitHub Copilot subscription? [Copilot chat](../README.md#github-copilot)
uses a GitHub credential, but normal chat still checks for an Azure endpoint
and key first. Installing from source does not remove that requirement.

## Build from source

Use this path to change the code, test a checkout, or run on a platform
without a suitable release binary.

### Before you clone

- Install [Git](https://git-scm.com/downloads) and the
  [.NET 10 Software Development Kit (SDK)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).
  `dotnet --list-sdks` should include a `10.x` entry. The runtime alone does
  not include the compiler or test runner.
- The first build needs access to the project's NuGet packages (from the
  package feed or a populated local cache). You do **not** need Azure
  credentials to run the version check or unit tests below. There is no
  `.env.example` to copy, and neither step needs a `.env` file.

### Clone and run the checkout

These commands work in PowerShell and Unix shells:

```sh
git clone https://github.com/SchwartzKamel/hopper.git
cd hopper
dotnet run --project azureopenai-cli/AzureOpenAI_CLI.csproj -- --version --short
```

`hopper` is the checkout directory. Stay there: `azureopenai-cli/` is the
source directory *inside* it. `dotnet run` restores dependencies and builds
what it needs; the `--` separates .NET's options from Hopper's. A version
number confirms you ran this checkout, not another `hopper` on your `PATH`.

To check the code before changing it, run the unit tests from the same directory:

```sh
dotnet test tests/AzureOpenAI_CLI.Tests/AzureOpenAI_CLI.Tests.csproj
```

To try a live request from source, follow [First run](../README.md#first-run)
and replace `hopper` with `dotnet run --project azureopenai-cli/AzureOpenAI_CLI.csproj --`
in its commands. You do not have to publish or install a second copy.

### Optional tools

| If you want to... | What you need |
|---|---|
| Use the [Makefile](../Makefile) shortcuts | Bash and GNU Make. On Debian/Ubuntu, `sudo apt install make` supplies Make; on macOS, the Xcode Command Line Tools (`xcode-select --install`) supply it. On Windows, run the Unix targets inside Windows Subsystem for Linux (WSL), with the SDK installed there. Native PowerShell can use the `dotnet` commands above without Make. |
| Install a native binary **from your changes** | For Linux, macOS, or WSL, also install the [native ahead-of-time compiler prerequisites](https://learn.microsoft.com/dotnet/core/deploying/native-aot/): for example, `clang` and `zlib1g-dev` on Ubuntu, or the Xcode Command Line Tools on macOS. |
| Work on the container image | Docker. `make build` builds the **image**, not the local executable. |
| Inspect structured output or integrate a text expander | `jq` for JSON, or [Espanso / AutoHotkey](espanso-ahk-integration.md) for text expansion. Neither is needed for plain text in a terminal. |

For the optional native install, run this from the checkout root in a Unix
shell. `make install` builds the native binary if missing or out of date,
installs it in `~/.local/bin`, and links the old `az-ai` name to it for
compatibility. No separate `make publish-aot` step is needed.

```sh
make install
export PATH="$HOME/.local/bin:$PATH"
hopper --version --short
```

## Things I had to ask

- **Setup said it saved my key. Why can't chat see it?** On native Windows
  and Unix with a custom `XDG_CONFIG_HOME`, the wizard's save path can differ
  from the startup load path. See [the paths and the workaround](prerequisites.md#where-the-wizard-saves-your-key).
- **Is my key valid if `hopper --doctor` is green?** Not necessarily. It checks
  host name lookup and local configuration without authenticating. For a
  rejected key or a missing deployment, start at [Troubleshooting](prerequisites.md#troubleshooting).

## Where to find things

- [CLI source](../azureopenai-cli/) and [unit tests](../tests/AzureOpenAI_CLI.Tests/)
  are in separate directories; the [solution](../azure-openai-cli.sln) is at the root.
- [Architecture](../ARCHITECTURE.md) explains the design. The
  [glossary](glossary.md) defines terms such as *deployment name* and *AOT*.
- [Configuration](config-reference.md) covers aliases and provider routes.
  [Recipes](use-cases.md) start with a task rather than a flag.

## Your first PR

A useful first pull request (PR) is a worked example or a definition of a term
you had to look up. For code changes, `make preflight` runs the project's
checks before a commit, including formatting, build, unit and integration
tests. In addition to the SDK and Unix build tools, the checks use Python 3
and Node.js with `npx` for Markdown linting. You do not need this gate just to
try Hopper. See the [preflight checklist and docs-only checks](../CONTRIBUTING.md#the-preflight-gate)
and [commit guidelines](../CONTRIBUTING.md#commits) when preparing a change.
