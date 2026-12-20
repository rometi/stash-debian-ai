# The image

What the stash-debian-ai image contains, how it differs from the official `stashapp/stash` image, and how to use it.
Status: current (2026-12-20)

## Why it exists
The official image is based on Alpine (musl libc), where PyTorch wheels cannot be installed. AI plugins such as Haven VLM Connector need PyTorch, OpenCV and decord. This image is the same Stash on Debian (glibc), so those plugins can install their dependencies. Decision: [../decisions/2026-10-26 - debian-base.md](../decisions/2026-10-26%20-%20debian-base.md).

## Contents (`Dockerfile`)
- Base `debian:trixie-slim`, pulled fresh on each build (`pull: true`), so every build picks up Debian security updates.
- Packages: the same as the official image (`ca-certificates curl tzdata ffmpeg libvips-tools`, Python 3 with `requests`, `requests-toolbelt`, `lxml`), plus `git`, required by PythonDepManager. Pip packages: `mechanicalsoup`, `cloudscraper`, `stashapp-tools`.
- Stash: the official `stash-linux` binary of release `STASH_VERSION` (build argument, mandatory), checked against the release's `CHECKSUMS_SHA1`, installed as `/usr/bin/stash`.
- `PIP_EXTRA_INDEX_URL=https://download.pytorch.org/whl/cpu`: plugins installing PyTorch get the CPU build, without several GB of NVIDIA libraries.
- `STASH_CONFIG_FILE=/root/.stash/config.yml`, user root, port 9999, `CMD ["stash"]`: identical to the official image.
- OCI labels: title, description, version (`STASH_VERSION`), license `AGPL-3.0`.
- x86_64 only.

## Usage
Replace `stashapp/stash:latest` with `ghcr.io/rometi/stash-debian-ai:latest` (or a pinned `vX.Y.Z`); volumes, ports and environment stay the same.

## Building locally
```
docker build --build-arg STASH_VERSION=0.32.1 -t stash-debian-ai:test .
```
The build fails on purpose if `STASH_VERSION` is missing or the checksum does not match.
