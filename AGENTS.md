# stash-debian-ai

Builds a Debian-based (glibc) Docker image of [Stash](https://github.com/stashapp/stash) with CPU-only PyTorch support, and publishes it to `ghcr.io/rometi/stash-debian-ai` from GitHub Actions. Nothing runs on rom's machines: the repository is only a Dockerfile and its CI.

Read `docs/status.md` first, then only what your task needs: `docs/index.md` lists every page. `CLAUDE.md` is a link to this file.

## Layout
| Path | Holds |
|---|---|
| `Dockerfile` | The image. Stays at the repository root, not in `sources/` (same exception as rom's infrastructure repositories: see `docs/decisions/`) |
| `.github/workflows/build.yml` | The only workflow: decides whether to build, then builds and pushes to GHCR |
| `README.md` | Public description and usage of the image |
| `LICENSE` | GNU AGPL-3.0, like Stash |
| `CHANGELOG.md` | What each change brought, newest first, dated (no version numbers of its own) |
| `docs/` | Maintainer documentation (in English): `status.md`, `backlog.md`, `index.md`, then `tech/`, `decisions/`, `history/` |

## Where to read
| For | Read |
|---|---|
| What the image contains and why | `docs/tech/image.md` |
| When and how the workflow builds and publishes | `docs/tech/build.md` |
| Where the project stands | `docs/status.md` |
| What is left to do | `docs/backlog.md` |
| Every page | `docs/index.md` |

Do not read `docs/history/` unless your task is about the past.

## Rules of this project
- **Every push to `main` that changes more than documentation runs a full build and republishes `latest`.** A push touching only `**.md` or `docs/**` is ignored by the workflow (`paths-ignore`). Group changes into as few pushes as possible; check the run afterwards (`gh run list -R rometi/stash-debian-ai`).
- `main` is protected by the ruleset `protect-default-branch`: no force push, no deletion. Never try to work around it.
- The repository is public: no secrets, no personal data, nothing about rom's machines or the content of his Stash library.
- Everything is in English: code, comments, commits, `README.md`, `CHANGELOG.md` and `docs/` (decision of 2026-12-20, see `docs/decisions/`).
- Every change to the image or the workflow updates `CHANGELOG.md` and, when it changes behaviour, `docs/` in the same commit.
- Do not confuse this repository with `stash-identification-pipeline`, a different, private project.
- Convention followed: Myrava's standard project convention (`profiles/standard/project-convention.md` in the Myrava repository), with the root-level `Dockerfile` exception above.
