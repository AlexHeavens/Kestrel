# Use cases

*Drafted by Claude Code from the repo on 2026-11-29; Alex to confirm.*

What this repo must keep doing across its tools, for its user. Each tool's own use cases live in `USE_CASES.md` in its folder. A change that drops or breaks one needs the user's say-so.

| Use case | Proved by |
|---|---|
| A merge to `main` publishes the image to Amazon ECR. | The publish steps of the `build-image-and-publish` job run only on `main`. Untested. |
| No secret reaches the repo. | The `.githooks/pre-commit` gitleaks scan and `.github/workflows/gitleaks.yml`. |
