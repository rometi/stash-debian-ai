# Changelog

What each change to the image and its build brought, newest first. The repository has no version numbers of its own (image tags follow Stash releases): entries are dated.

## 2026-12-20
- `LICENSE` added: GNU AGPL-3.0, the license of Stash and the one the image label already declared.
- Build workflow: pushes that only change documentation (`**.md`, `docs/**`) no longer trigger a build, so they no longer republish `latest`.
- Repository brought to rom's standard project convention: `AGENTS.md` (with `CLAUDE.md` linking to it) and maintainer documentation in `docs/` (status, backlog, image and build references, decisions, history). The image itself is unchanged.

## 2026-12-19
- Build workflow: the Stash release lookup now sends the workflow's `GITHUB_TOKEN`. Anonymous GitHub API calls share a 60 requests/hour limit per hosted-runner IP, which made some nightly runs fail with HTTP 403.
- Build workflow: actions bumped to their Node 24 releases (`actions/checkout` v7, `docker/login-action` v4, `docker/setup-buildx-action` v4, `docker/build-push-action` v7).

## 2026-10-26
- Project translated to English; a new build cancels any build it supersedes.
- First version: Debian-based Stash image with PyTorch support, published to GHCR by a daily, monthly and on-push workflow.
