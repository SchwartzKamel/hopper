# Run hopper with Nix

The [in-repo flake](../../packaging/nix/flake.nix) declares a default `hopper` app for `x86_64-linux` and
`aarch64-darwin`. Its SHA-256 pins match the published release digests. The flake has not been built or run on
a Nix machine; checking the hashes does not test unpacking or execution.

With `nix-command` and `flakes` enabled, request the version without adding anything to your profile:

```sh
nix run 'github:SchwartzKamel/hopper?dir=packaging/nix' -- --version --short
```

Arguments after `--` go to `hopper`. This use of `nix run` leaves no profile entry to uninstall.
