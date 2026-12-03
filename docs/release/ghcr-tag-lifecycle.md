# Hopper image tags

The only image receiving new releases is `ghcr.io/schwartzkamel/hopper`. One image digest can have several tags; these are not separate release lines. The [`docker-publish` job](../../.github/workflows/release.yml) defines the tags and attests the digest.

| Reference | What it identifies | When to use it |
|---|---|---|
| `:2.4.0` | A release version, **without** the Git tag's `v` prefix. Published version tags are not reused. | Trying a specific release. |
| `:2.4`, `:2`, `:latest` | Moving tags for the minor series, major series, and latest stable release. | Development, where picking up an update is intentional. |
| Short commit SHA | A build from that release commit. The workflow's `type=sha,prefix=` rule uses the bare short SHA. | Tracing a build, not a production pin. |
| `@sha256:<digest>` | The exact image manifest, independent of where a tag points later. | Reproducible deployments and rollbacks. |

The metadata rules retain a pre-release suffix rather than advancing stable tags. That does **not** make a `v...-rc.N` tag a safe rehearsal: it triggers the production workflow. See the [pre-release policy](semver-policy.md#6-pre-10-and-pre-release-identifiers).

## Pin or roll back a deployment

1. Pick a release version. Use `docker buildx imagetools inspect ghcr.io/schwartzkamel/hopper:2.4.0` to read its manifest digest.
2. [Verify the build provenance](../verifying-releases.md) for the expected workflow and tag. Use `ghcr.io/schwartzkamel/hopper@sha256:<verified-digest>` in your deployment.
3. If an update fails, restore your **previous verified digest**. Maintainers fix forward with a new version; they do not move a published version tag to different bytes.

Retract a release only through the [security reporting process](../../SECURITY.md) or an approved legal takedown. Keep the release and changelog records pointing readers to the advisory and replacement.

## Before the rename

The v2.4.0 image was copied to the Hopper path **by digest**, not rebuilt. Its provenance still names the repository that built it. The former unsuffixed image path is frozen at v2.4.0; older tags stay at their historical locations. None is a second current release. See the [release inventory](artifact-inventory.md) for today's download names.
