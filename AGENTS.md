# Agent notes

## GitHub Actions cost (do not reverse)

The Actions quota is limited and macOS minutes bill 10x, Windows 2x. Do not add `push`, `pull_request`, `merge_group` or `schedule` triggers to checks, tests or deploys, do not make macOS or Windows run by default, and do not remove `fail-fast`, `timeout-minutes` or `concurrency` from the workflows. Debug locally, not in CI. Reasons and what runs in `.github/README.md`.
