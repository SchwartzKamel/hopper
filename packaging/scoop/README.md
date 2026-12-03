# Scoop bucket -- `hopper`

> "Scoop bucket? I got a guy. It's handled." -- Bob Sacamano

[hopper.json](hopper.json) is the tracking manifest. The published bucket,
`SchwartzKamel/scoop-bucket`, mirrors it as `bucket/hopper.json`. The `az-ai@<version>` manifests under
[versions/](versions/) are [historical pins](../README.md#historical-pins).

## Install (end-user)

```powershell
scoop bucket add schwartzkamel https://github.com/SchwartzKamel/scoop-bucket
scoop install schwartzkamel/hopper
```

See the [Scoop guide](../../docs/distribution/scoop.md) for the version check and removal. The manifest's pins
have been checked; installation on Windows has not been verified.

## Publish (ops action)

Full step-by-step runbook: **[`docs/runbooks/packaging-publish.md`](../../docs/runbooks/packaging-publish.md)**.

## Hash provenance

The [manifest checker](../../scripts/check-manifests.py) compares each architecture's ZIP name and SHA-256
with the GitHub Release's `digests.txt`. The tracking manifest's `autoupdate` uses that same file.

## NOTICE bundling (Windows)

The release ZIP contains `NOTICE`, `THIRD_PARTY_NOTICES.md`, and `LICENSE` next to `hopper.exe` inside
`hopper-<version>-<rid>/`. The manifest's `extract_dir` selects that directory; `post_install` lists the notice paths.
