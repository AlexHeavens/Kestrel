# Use cases

*Drafted by Claude Code from the repo on 2026-11-29; Alex to confirm.*

What this repo must keep doing for Alex. A change that drops or breaks one needs his say-so.

| Use case | Proved by |
|---|---|
| I get a map of Edinburgh's wards, each coloured by the party that won most votes in 2022. | `tests/smoke_test.bash` checks that `index.html` is written, in the `test` job of `.github/workflows/test-and-publish.yaml`. That the colours match the results is untested. |
| I hover over a ward to see its results. | Untested. |
| The image serves the map on port 8080, with a `/health` endpoint for the load balancer. | `tests/e2e_test.bash`, in the `build-image-and-publish` job. |
| A merge to `main` publishes the image to Amazon ECR. | The publish steps of the `build-image-and-publish` job run only on `main`. Untested. |
| No secret reaches the repo. | The `.githooks/pre-commit` gitleaks scan and `.github/workflows/gitleaks.yml`. |
