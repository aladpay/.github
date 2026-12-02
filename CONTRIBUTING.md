# Contributing to Alad

These conventions apply to every repository in the `aladpay` organization unless a repo says otherwise.

## Branches and pull requests

- `main` is always deployable. Every push to `main` that passes CI is deployed to production.
- Work on a short-lived branch and open a pull request into `main`.
- CI must be green before merging. Keep PRs small and focused on one change.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/) prefixes:

`feat:` · `fix:` · `chore:` · `ci:` · `deps:` · `docs:` · `refactor:` · `test:`

## Secrets

Never commit credentials, tokens or production `.env` files. Use GitHub Actions secrets and variables, and keep only `*.example` env files in git.

## Security issues

Do not file security problems as issues. See [SECURITY.md](SECURITY.md).
