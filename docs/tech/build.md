# The build workflow

How `.github/workflows/build.yml` decides to build, what it publishes, and what to do when it fails.
Status: current (2026-12-20)

## Triggers
| Trigger | When | Builds |
|---|---|---|
| `schedule` | every day at 04:17 UTC | only if `v<latest stash>` is not yet on GHCR, or if the day is the 1st of the month (Debian security updates) |
| `push` | every push to `main`, except when every changed file is documentation (`**.md`, `docs/**`, via `paths-ignore`) | always (full build, republishes `latest`) |
| `workflow_dispatch` | "Run workflow" button, or `gh workflow run build -R rometi/stash-debian-ai` | always |

`concurrency: build` with `cancel-in-progress`: a new run cancels the one it supersedes.

## Steps
1. **Latest Stash release**: `GET https://api.github.com/repos/stashapp/stash/releases/latest`, authenticated with the workflow's `GITHUB_TOKEN` (anonymous calls share a 60 requests/hour limit per runner IP and failed with HTTP 403; see [../history/2026-12-19-ci-maintenance.md](../history/2026-12-19-ci-maintenance.md)). Outputs the version without its `v` and the lower-case image name.
2. **Log in to GHCR** with `GITHUB_TOKEN` (`packages: write`).
3. **Check whether a build is needed**: for a scheduled run outside the 1st, `docker manifest inspect <image>:v<version>`; if the tag exists, the run stops there (about 15 seconds).
4. **Checkout, Buildx, build and push** (only when needed): context `.`, `pull: true`, build argument `STASH_VERSION`, tags `latest` and `v<version>`. A full run takes about 1.5 minutes.

Actions in use (Node 24 releases): `actions/checkout@v7`, `docker/login-action@v4`, `docker/setup-buildx-action@v4`, `docker/build-push-action@v7`.

## Secrets and permissions
Only the automatic `GITHUB_TOKEN` (`contents: read`, `packages: write`). No repository secret is defined or needed.

## When a run fails
- Read it: `gh run list -R rometi/stash-debian-ai`, then `gh run view <id> -R rometi/stash-debian-ai --log-failed`.
- Release lookup fails: GitHub API outage or rate limit; check the token is still sent.
- Checksum step fails: the release changed its asset names (`stash-linux`, `CHECKSUMS_SHA1`); adapt the Dockerfile.
- A failed nightly run is retried by the next night; to rebuild at once, run the workflow by hand.
