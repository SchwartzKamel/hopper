# Homebrew tap -- `hopper`

> "Homebrew? I know a guy. Done. Next problem." -- Bob Sacamano

[Formula/hopper.rb](Formula/hopper.rb) is the tracking formula. The published tap,
`SchwartzKamel/homebrew-tap`, mirrors this directory. `Aliases/az-ai` points to `hopper`;
the `Formula/az-ai@<version>.rb` files are [historical pins](../README.md#historical-pins).

## Install (end-user)

```sh
brew install schwartzkamel/tap/hopper
```

See the [Homebrew guide](../../docs/distribution/homebrew.md) for supported targets, the version check, and removal.
There is no Intel Mac archive in the current release matrix.

## Publish (ops action)

Full step-by-step runbook: **[`docs/runbooks/packaging-publish.md`](../../docs/runbooks/packaging-publish.md)**.

## Hash provenance

The [manifest checker](../../scripts/check-manifests.py) compares the tracking formula's archive names and
SHA-256 hashes with the GitHub Release's `digests.txt` before the formula is mirrored.
