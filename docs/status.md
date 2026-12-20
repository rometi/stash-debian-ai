# Status

What stash-debian-ai publishes and what changed recently.
Status: current (2026-12-20)

## Current state
- Image `ghcr.io/rometi/stash-debian-ai`, tags `latest` and `v<stash version>`; Stash's latest release on 2026-12-20 is v0.32.1.
- Build workflow healthy: the last pushes (2026-12-19 and 2026-12-20) and the nightly check of 2026-12-20 succeeded. Details: [tech/build.md](tech/build.md).
- Licensed under AGPL-3.0, like Stash (`LICENSE`).
- Failed runs are part of rom's monitoring lists (`Files-shared/infra/rom-itx/monitoring.md` on pCloud, tier-3).
- Repository public, `main` protected by the ruleset `protect-default-branch` (no force push, no deletion).
- Maintainer documentation mirrored read-only to rom's shared notes (`Files-shared/projects/stash-debian-ai/repo-mirror/` on pCloud) from a local clone, hourly; the mirror copies the local `main` branch, so pull that clone after pushing from elsewhere.

## Last delivered
- 2026-12-20: `LICENSE` (AGPL-3.0) added; failed runs listed in rom's monitoring lists (`Files-shared/infra/rom-itx/monitoring.md`).
- 2026-12-20: documentation-only pushes no longer trigger a build.
- 2026-12-20: repository brought to the standard convention (`AGENTS.md`, `docs/`); changelog added.
- 2026-12-19: release lookup authenticated (fixes nightly HTTP 403); actions bumped to Node 24 releases.
- 2026-10-26: project translated to English; superseded builds cancelled.
