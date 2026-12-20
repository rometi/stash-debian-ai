# 2026-12-20 - Repository layout and documentation language

Decision by rom, on 2026-12-20, when the repository was brought to the standard project convention.
Status: current (decision).

## What is decided
- **Language**: all documentation (`AGENTS.md`, `docs/`) is in English, like `README.md` and `CHANGELOG.md`, although rom's convention says documentation content is in French: the repository is public.
- **Layout**: `Dockerfile` stays at the repository root instead of moving to `sources/`, like the exception granted to rom's infrastructure repositories; `.github/` must stay at the root anyway.
- **Documentation**: the full `docs/` tree (`index.md`, `status.md`, `backlog.md`, `tech/`, `decisions/`, `history/`), despite the small size of the repository.

## Why
A public, English-language repository should not mix languages. Docker and GitHub Actions expect a root-level `Dockerfile`, and moving it would change the build for no benefit. A full `docs/` keeps the repository aligned with rom's other projects and their pCloud mirror.
