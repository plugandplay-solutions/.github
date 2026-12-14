# plugandplay-solutions/.github

Org-wide defaults for Plug&Play:

- `.github/workflows/` holds **reusable workflows** that every repo calls with `uses:`. Fix CI once here and every repo picks it up.
- `pull_request_template.md`, `CONTRIBUTING.md` and `SECURITY.md` are the defaults for any repo that does not ship its own.
- `profile/README.md` is the public org profile.

This repo is public on purpose: it holds no secrets, and GitHub only shares templates org-wide from a public `.github` repo.

## Reusable workflows

| Workflow | What it does |
| --- | --- |
| `python-ci.yml` | `uv sync`, `ruff check`, `ruff format --check`, `pytest` |
| `pr-title.yml` | Checks the PR title follows Conventional Commits |
| `gitleaks.yml` | Scans the git history for committed secrets |

Call them from a repo like this:

```yaml
jobs:
  ci:
    uses: plugandplay-solutions/.github/.github/workflows/python-ci.yml@main
```
