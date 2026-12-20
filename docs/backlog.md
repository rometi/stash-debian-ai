# Backlog

What is left to do on stash-debian-ai, in order. Decisions are rom's to make.
Status: current (2026-12-20)

## Workstreams
1. **Skip builds for documentation-only pushes**: add `paths-ignore` (`docs/**`, `*.md`, `AGENTS.md`, `CLAUDE.md`) to the `push` trigger, so a doc change no longer rebuilds and republishes `latest`. Depends on: rom's go-ahead.
2. **License file**: the image label says `AGPL-3.0` (Stash's license) but the repository has no `LICENSE` file. Depends on: rom's choice of license for the repository itself.
3. **Monitoring of failed runs**: a failed nightly build is only visible in GitHub (e-mail notification of the account). Depends on: whether rom wants it in his monitoring lists.
