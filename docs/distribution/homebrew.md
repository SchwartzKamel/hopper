# Install hopper with Homebrew

On Apple Silicon macOS or on Linux with glibc (x64 or ARM64), install from the project's tap:

```sh
brew install schwartzkamel/tap/hopper
hopper --version --short
```

Homebrew checks the downloaded archive against the SHA-256 in the [formula](../../packaging/homebrew/Formula/hopper.rb).
The version command prints the installed version without credentials. A [v2.4.0 install from the published tap](../exec-reports/s04e32-the-tap.md)
verified that `hopper` and its `az-ai` compatibility link both report `2.4.0`.

To remove the package, run `brew uninstall hopper`.
