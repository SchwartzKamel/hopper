# Install hopper with Scoop

On Windows x64 or ARM64, add the `schwartzkamel` bucket once, then install the package and check its version:

```powershell
scoop bucket add schwartzkamel https://github.com/SchwartzKamel/scoop-bucket
scoop install schwartzkamel/hopper
hopper --version --short
```

The [manifest](../../packaging/scoop/hopper.json) selects the ZIP for your architecture and maps both `hopper` and
the compatibility name `az-ai` to `hopper.exe`. Its download URLs and SHA-256 hashes have been checked against the
release's `digests.txt`; an end-to-end Scoop install on Windows has not been verified.

To remove the package, run `scoop uninstall hopper`.
