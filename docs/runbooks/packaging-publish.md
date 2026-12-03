# Packaging publish runbook -- Homebrew tap + Scoop bucket

The tap and bucket distribute the **same Hopper release** as the direct
download. They are mirrors of the manifests in `packaging/`, not places to
build binaries or assign versions. Nix consumers use the in-repo flake.
For end-user install choices, see the [distribution guides](../distribution/README.md).

## Quick path: after each release

1. Lippman completes [artifact and provenance verification](../release/artifact-inventory.md#6-validation).
   Open a hash-sync PR for the three rolling manifests. Check against the
   **published** `digests.txt` for that tag (section 4), then merge.
2. From the **merged hash-sync commit**, not the earlier release tag, Bob can
   preview the mirrors with `scripts/publish-taps.sh --dry-run`. It checks the
   pins and shows changes in temporary clones; it does not push. Stop for
   unexpected removals, especially frozen pins.
3. Only for an approved publish, run [`scripts/publish-taps.sh`](../../scripts/publish-taps.sh).
   It rechecks the pins, prepares both mirrors and pushes only changed repos.
   The two pushes are sequential, not atomic.
4. Verify the installs below on clean, supported hosts. Report the package,
   host and observed `hopper --version --short` before announcing.

## 1. Prerequisites

Use the reviewed checkout at the repository root, Python 3, Git and maintainer
push access to `SchwartzKamel/homebrew-tap` and `SchwartzKamel/scoop-bucket`
(SSH by default). Both repositories already exist. The release workflow does
not update them; no repository creation or new CI token is needed.

## 2. Homebrew tap publishing

The script mirrors `packaging/homebrew/Formula/` to `Formula/`; the rolling
formula is `hopper.rb`. In the hash-sync PR, update its URLs, SHA-256 pins
and version assertions together. After publish, on supported macOS or Linux:

```sh
brew install schwartzkamel/tap/hopper
brew audit --strict --online schwartzkamel/tap/hopper
brew test schwartzkamel/tap/hopper
hopper --version --short
```

## 3. Scoop bucket publishing

The rolling manifest `packaging/scoop/hopper.json` lands at `bucket/hopper.json`
**under the same name**. Keep the tag, archive name, `extract_dir`, version
and hash consistent for both Windows architectures. After publish, in a clean
Windows PowerShell session with Scoop installed:

```powershell
scoop bucket add schwartzkamel https://github.com/SchwartzKamel/scoop-bucket
scoop install schwartzkamel/hopper
hopper --version --short
```

## 4. Hash sync verification

In the hash-sync PR, set `DIGESTS` to the path to the target release's downloaded
`digests.txt`. Check the rolling Homebrew and Scoop manifests **and**
`packaging/nix/flake.nix` from the repository root:

```sh
python3 scripts/check-manifests.py --digests "$DIGESTS"
```

Require exit 0 and a match for every intended pin. The checker compares URLs,
filenames and hashes (including Nix SRI) with the published archive hashes.
Without `--digests` it fetches `digests.txt` for the versions the manifests
name; that alone does not establish that they all target the **new** version.
Leave historical pins unchanged. A passing check is not an install test.

## 5. Announce -- what to update after tap/bucket go live

Bob confirms both mirrors, Puddy records the install results, Jackie clears
any naming or attribution change, and Lippman signs off on the announcement.
If a host is unavailable, record **pins checked; install not exercised** and
follow the [checklist's waiver process](../release/pre-release-checklist.md).
For v2.4.0, Homebrew has a recorded install; Scoop and Nix have checked pins,
not recorded installs.

## 6. Troubleshooting

- **Hash mismatch:** hold the mirror. Compare the pin against the verified
  release. Fix a bad manifest in the source PR; for suspect published bytes
  or provenance, stop and involve Newman. Never rebuild a public tag to fit a pin.
- **Unexpected deletion:** the script replaces managed directories. Inspect the
  source change; do not remove a frozen pin without Lippman and Jackie's approval.
- **Only one mirror updated:** fix access or connectivity, then rerun the script
  from the same reviewed commit. An unchanged mirror gets no new commit.
