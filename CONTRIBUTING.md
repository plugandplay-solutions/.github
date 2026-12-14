# Contributing

1. Pick or create a Linear issue and use its "copy git branch name" for your branch.
2. Keep branches short-lived: merge within a day or two. Hide unfinished work behind a flag.
3. Open a PR into `main`. The title follows [Conventional Commits](https://www.conventionalcommits.org/): `feat: ...`, `fix: ...`, `chore: ...`.
4. CI must be green. Approval is optional; ask for a review on risky changes.
5. Squash merge. The PR title becomes the commit message.

Run `make setup` once, then `make lint test` before pushing. Pre-commit hooks run the formatter and the secret scanner.

Never commit secrets. Local secrets go in a git-ignored `.env`.
