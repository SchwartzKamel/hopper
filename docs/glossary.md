# Project Glossary

Plain-English definitions for terms used in the Hopper docs. To try the
released executable, start with [Install](../README.md#install) and
[First run](../README.md#first-run). The old `az-ai` command is a
compatibility name for Hopper, not a second release.

> Maintained by Lloyd Braun (the junior dev who actually asked) and
> seeded by Babu Bhatt during S02E08 "The Translation".

---

## Terms

### AOT

Ahead-of-time compilation: the code is compiled for a specific operating
system and processor before you run it. Hopper uses native AOT for fast
startup. The release executable needs neither a .NET runtime installation
nor the tools used to compile it.

### API key

A secret that authenticates a request to an application programming
interface (API). `AZUREOPENAIAPI` holds the Azure OpenAI key. Use a
[hidden prompt](prerequisites.md#quick-setup), not a command containing
the key itself.

### CLI

Command-line interface. Here that is the `hopper` command you run in a
terminal or script; `hopper --help` describes its options.

### Conventional Commits

The commit-message format this project uses. Subjects are
`type(scope): subject` -- lowercase type, imperative mood, 72-char
ceiling. Accepted types: `feat`, `fix`, `docs`, `style`, `refactor`,
`perf`, `test`, `build`, `ci`, `chore`, `bench`, `security`. Bodies
explain the *why*; trailers carry provenance (notably the
`Co-authored-by: Copilot` line for AI-assisted work). Full rule sheet
in the [commit guide](../.github/skills/commit.md). Spec: <https://www.conventionalcommits.org>.

### CJK

Chinese / Japanese / Korean. The shorthand for "wide" characters that
occupy two terminal columns instead of one. Anything that aligns text in
columns (help text, tables, the spinner clear-string) has to account for
this or layout breaks.

### Deployment name

The name **you or your administrator gave a model deployment** on an
Azure resource. If the catalog model is `gpt-4o` and you deployed it
as `my-chat`, `AZUREOPENAIMODEL` should be `my-chat`. A Hopper *alias*
is an optional local nickname for a deployment; it does not create one.

### DPAPI

Windows Data Protection API. The optional [PowerShell setup script](../scripts/setup-secrets.ps1)
can use it to encrypt a file for the current Windows user and load the
values through that user's PowerShell profile. The built-in `hopper --setup`
wizard does **not** use DPAPI; it saves a plaintext `env` file.

### Endpoint

The address of a service. For Azure OpenAI, `AZUREOPENAIENDPOINT` is the
HTTPS **resource URL**, such as `https://your-resource.openai.azure.com/`.
Do not append an API operation or deployment path; Hopper builds the request.

### GitHub Copilot

A model provider Hopper can call using a GitHub credential, separately
from an Azure key. Hopper talks to the Copilot API directly; you do not
need the Copilot CLI or SDK. Normal chat still checks for an Azure
endpoint and key before routing. See [Copilot setup](../README.md#github-copilot).

### i18n

Internationalization. The "18" is the count of letters between the `i`
and the `n` in "internationalization". It refers to the engineering
work of making software *ready* for translation: externalizing strings,
avoiding mid-sentence concatenation, using locale-aware number/date
formatting. i18n is preparation. (Lloyd: "But isn't translation
i18n?" -- no, that's l10n.)

### l10n

Localization. The "10" is the letter count between the `l` and the `n`
in "localization". This is the actual translation work plus
locale-specific rendering: `de-DE` translations of strings, comma vs.
dot as decimal separator, 24-hour vs. 12-hour time, currency symbols.
l10n is delivery; i18n is preparation. You can't do l10n competently if
the i18n hasn't been done first.

### libsecret

A library for talking to a Linux desktop Secret Service such as GNOME
Keyring. Installing libsecret or its `secret-tool` command does not change
how Hopper stores keys. The built-in wizard writes plaintext; the optional
[Unix helper](../scripts/setup-secrets.sh) offers file encryption with
GnuPG, not libsecret.

### LOLBin

Living off the land binary. An executable already on a machine that is
reused for another task. The presence of system credential utilities is
not evidence that Hopper uses them: see [where the wizard saves your key](prerequisites.md#where-the-wizard-saves-your-key).

### MCP

Model Context Protocol. A common way for applications to expose tools
to one another. Hopper can serve tools with `hopper mcp serve` or connect
to an external tool server. See the [tool interoperation examples](use-cases-git-and-agent-interop.md).

### PATH

The list of directories your shell searches when you type a command. If
you extracted Hopper but did not add its directory to `PATH`, run it from
that folder as `./hopper` on Unix or `.\hopper.exe` in PowerShell.

### Preflight

The checks a contributor runs before committing a code change. The
`preflight` target in the [Makefile](../Makefile) runs formatting,
documentation and script checks, a Release build, tests, and checks on
evaluation data and the change report. It is not an install step.
See the [contributor checklist](../CONTRIBUTING.md#the-preflight-gate).

### Provider

The service that receives a model request. The model's configured route
determines the provider; choosing a model does not grant an account access
to it. See [choosing a provider and model](../README.md#choosing-a-provider-and-model).

### RPM

Requests Per Minute. One of the two Azure OpenAI quota units (the other
is TPM). When you provision a model deployment, Azure assigns it an
RPM ceiling based on the SKU. Going over returns HTTP 429.

### RTL

Right-to-left. The text direction used by Arabic, Hebrew, Persian, and
Urdu. Affects two things in a CLI: (1) string concatenation
(`"prefix" + variable + "suffix"` reads garbled when the surrounding
language is RTL), and (2) terminal column ordering for any layout that
assumes columns flow left-to-right. The Unicode Bidi Algorithm handles
inline mixed-direction text in compliant terminals; layout assumptions
in *our* code are still our problem.

### SBOM

Software Bill of Materials. A machine-readable inventory of every
dependency and version that went into a built artifact. Each release
binary in this project ships with a CycloneDX 1.7 JSON SBOM so
downstream consumers can feed it to their own scanners (Grype, Trivy,
OSV) and verify supply-chain provenance against the build
attestations. See [Verifying releases](verifying-releases.md).

### SDK / runtime (.NET)

The **runtime** executes managed .NET applications. The **Software
Development Kit (SDK)** includes the runtime plus tools such as `dotnet build`
and `dotnet test`. You need the .NET 10 SDK to [work from source](onboarding.md#build-from-source),
not to run the Hopper release.

### SLO

Service level objective. A target for behavior users can observe, such
as the proportion of requests that complete within a given time.

### stdin / stdout

Standard input and standard output: the streams a command reads and
writes. A pipe (`|`) connects one command's output to the next command's
input. `hopper --raw` puts the reply on standard output without decoration
or a trailing newline.

### SSRF

Server-Side Request Forgery. The class of attack where a user-supplied
URL tricks the server into fetching from an internal address it
shouldn't be able to reach (cloud metadata endpoints, internal
services, `localhost`). The `web_fetch` tool defends against this by
refusing private IP ranges and re-validating the final URL after
following redirects. Newman's territory.

### Trivy

A container and filesystem vulnerability scanner from Aqua Security.
The CI docker job builds the image and runs Trivy against it; CVEs
above a configured severity threshold fail the build. Also one of the
recommended scanners for consuming our release SBOMs (alongside Grype
and OSV). Project page: <https://github.com/aquasecurity/trivy>.

### TPM

Tokens Per Minute. The other Azure OpenAI quota unit. Counts both
prompt and completion tokens. The constraining quota is whichever of
TPM or RPM you hit first. See the [cost guide](cost-optimization.md).

### WSL

Windows Subsystem for Linux. A Linux shell running under WSL has its own
home directory and environment. Settings for Linux Hopper there are not
automatically settings for `hopper.exe` in native Windows PowerShell.

### XDG_CONFIG_HOME

An environment variable that overrides the usual `~/.config` directory on
Unix. Hopper's setup wizard honors this when writing a file; its startup
loader still looks for `~/.config/az-ai/env`. See [save and load paths](prerequisites.md#where-the-wizard-saves-your-key).

---

## Added in S02E15 "The Lawyer"

### MIT vs Apache 2.0

Both are permissive, attribution-only OSS licenses, and from a user's
perspective they let you do basically the same things: use the code,
ship it, modify it, sell it, all without paying anyone or releasing
your own source. Apache 2.0 adds two things MIT does not have: an
explicit patent grant (which terminates if you sue contributors over
patents in their contribution), and a `NOTICE` file convention --
downstream redistributors must preserve any upstream `NOTICE` text
alongside the license. MIT has neither, which is why MIT fits in one
paragraph and Apache 2.0 fits on four pages. Both are compatible with
this project; both require attribution in `THIRD_PARTY_NOTICES.md`.

### GPL contagion

Shorthand for the way GPL-family licenses (GPL, AGPL, LGPL with
caveats) require derivative works to be released under the same
license. Statically linking or otherwise baking GPL code into your
binary forces the binary as a whole to be offered under the GPL too,
which means publishing your source under terms that let downstream
users do the same. AGPL extends this trigger to network use, not just
distribution. For a permissive CLI like Hopper, allowing a
GPL-family package into the runtime closure would force a relicense or
a removal -- which is why `docs/legal/license-audit.md` tracks GPL
findings as release-blocking rather than as paperwork.

---

## Conventions for new entries

- One H3 per term, alphabetical order within each addition.
- Definition first sentence. Context second. Why-we-care third.
- Link to the relevant source file or doc when one exists.
- ASCII only. No smart quotes, em-dashes, or en-dashes (docs-lint).
- New episodes append; do not rewrite existing entries without a note
  in the relevant exec report.
