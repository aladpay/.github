# Contributing to Alad

Thanks for helping. These conventions apply to every repository in the `aladpay` organization
unless a repository says otherwise.

## Issues

- **Bug in an SDK or plugin:** open an issue in that repository. Include the SDK or plugin version,
  your platform version (for example PHP 8.3, Odoo 19.0 or ERPNext v16), what you expected and what
  happened. Remove API keys and customer data from logs before you paste them.
- **Questions about your Alad account or a payment:** email [support@alad.et](mailto:support@alad.et).
  Issues are public, so don't post account details in them.
- **Security problems:** never file these as issues. See [SECURITY.md](SECURITY.md).

## Pull requests

- Work on a short-lived branch and open a pull request into the default branch. That is `main` in
  most repositories. The Odoo module uses one branch per Odoo version (`18.0`, `19.0`, `20.0`), so
  target the version your change is for.
- Keep each PR small and focused on one change, and add or update tests for it.
- CI must pass before a PR is merged. Each repository's README explains how to run its checks
  locally.
- The SDKs share one API surface. If you add an option to one, open an issue so the others can
  follow.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/) prefixes:

`feat:` · `fix:` · `chore:` · `ci:` · `deps:` · `docs:` · `refactor:` · `test:`

## Secrets

Never commit credentials, API keys, tokens or production `.env` files. Use GitHub Actions secrets
and variables, and keep only `*.example` env files in git. Tests and examples use fake keys and a
mocked API.

## Licensing

By contributing, you agree that your contribution is licensed under the license of the repository
you contribute to.
