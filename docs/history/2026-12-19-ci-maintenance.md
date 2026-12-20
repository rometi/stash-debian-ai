# 2026-12-19 - CI maintenance: release lookup 403 and Node 24 actions

What failed in the build workflow in December 2026 and how it was fixed.
Status: historical (as of 2026-12-20).

## Release lookup failing with HTTP 403
- Symptom: some nightly runs failed at the first step ("Latest Stash release") with HTTP 403 from `api.github.com`.
- Cause: the call was anonymous. Anonymous GitHub API calls are limited to 60 requests per hour per IP address, and GitHub-hosted runners share their IP addresses with many other jobs.
- Fix (`c9263dd`): the call sends `Authorization: Bearer $GITHUB_TOKEN`, which has its own, much higher limit.

## Node 24 actions
- Commit `cfca2d9` moved off the actions' Node 20 releases and bumped every action to its Node 24 release: `actions/checkout` v7, `docker/login-action` v4, `docker/setup-buildx-action` v4, `docker/build-push-action` v7.

## Verification
- Push builds of `c9263dd`, `cfca2d9` and `de7cf9a` (the changelog) succeeded on 2026-12-19 and 2026-12-20; the nightly check of 2026-12-20 succeeded and found nothing to build.
