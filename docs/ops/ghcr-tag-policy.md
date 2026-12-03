# Operating the Hopper container image

Use `ghcr.io/schwartzkamel/hopper`. For production, record the verified `@sha256:` digest, not a floating tag. If a rollout fails, redeploy the last known-good digest; don't retag a release.

The [image tag policy](../release/ghcr-tag-lifecycle.md) is the source of truth for version tags, moving tags, and the registry rename. See [Verifying releases](../verifying-releases.md) for provenance and the [release runbook](../runbooks/release-runbook.md) for publishing. There is no separate `az-ai` image release to monitor.
