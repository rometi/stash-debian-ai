# 2026-10-26 - Debian base instead of Alpine

Decision by rom, when the project was created (written down on 2026-12-20 from the repository's first commits).
Status: current (decision).

## What is decided
- The image is built on Debian (`debian:trixie-slim`) instead of Alpine, with the official Stash binary, and stays a drop-in replacement for `stashapp/stash` (same paths, user, port).
- PyTorch is pointed at its CPU index (`PIP_EXTRA_INDEX_URL`): no NVIDIA libraries.
- The image is built and published by GitHub Actions only, to GHCR; nothing is built on rom's machines.
- The project is public and in English (translated on 2026-10-26).

## Why
PyTorch has no musl wheels, so AI plugins such as Haven VLM Connector cannot install their dependencies in the official Alpine image. CPU-only PyTorch keeps the image small, since the plugins run on CPU.
