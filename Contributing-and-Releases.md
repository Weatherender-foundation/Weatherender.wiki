# Contributing & Releases

Contributions are welcome, from bug reports and documentation improvements to code and tests. This page summarizes the workflow; the repository's [contribution guide](https://github.com/Weatherender-foundation/Weatherender/blob/main/CONTRIBUTING.md) and [release guide](https://github.com/Weatherender-foundation/Weatherender/blob/main/docs/RELEASING.md) are the source of truth.

## Before you begin

1. Search [existing issues](https://github.com/Weatherender-foundation/Weatherender/issues) to avoid duplicating a report or proposal.
2. For a substantial change, open an issue first to discuss the intended behavior and scope.
3. Read the [Code of Conduct](https://github.com/Weatherender-foundation/Weatherender/blob/main/CODE_OF_CONDUCT.md).

For security vulnerabilities, do **not** create a public issue. Follow the private disclosure instructions in the [Security Policy](https://github.com/Weatherender-foundation/Weatherender/blob/main/SECURITY.md).

## Development workflow

1. Create a focused branch from `main`, such as `feature/...` or `fix/...`.
2. Make the smallest complete change that addresses the issue.
3. Add or update tests when behavior changes.
4. Run the relevant tests and quality checks before opening a pull request.
5. Open a pull request against `main` and describe the change, motivation, and verification.

Weatherender uses Docker Compose for local development and its tests require a dedicated PostgreSQL test database. Start with [[Quick Start & Installation|Quick-Start-and-Installation]] and use the test instructions in the repository README.

## Code quality and commit messages

The project uses Python 3.13+, pytest, Ruff, Mypy, and pre-commit hooks. The repository's contribution guide documents installing and running those hooks.

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/), for example:

```text
feat: add forecast filter
fix: handle empty city input
docs: clarify local setup
```

Use a concise English imperative, and keep each pull request focused and reviewable.

## Releases

Releases are managed by project maintainers. The documented process is to update the version in `pyproject.toml`, update the changelog, push the release commit, and create a matching `vX.Y.Z` tag. The PyPI workflow verifies and publishes tagged releases using Trusted Publishing (OIDC); the GHCR image is published by its own workflow on pushes to `main`.

See the complete [release process](https://github.com/Weatherender-foundation/Weatherender/blob/main/docs/RELEASING.md) for prerequisites, versioning guidance, and rollback steps.

## Project policies

- [Code of Conduct](https://github.com/Weatherender-foundation/Weatherender/blob/main/CODE_OF_CONDUCT.md)
- [Security Policy](https://github.com/Weatherender-foundation/Weatherender/blob/main/SECURITY.md)
- [Governance](https://github.com/Weatherender-foundation/Weatherender/blob/main/GOVERNANCE.md)
- [Support](https://github.com/Weatherender-foundation/Weatherender/blob/main/SUPPORT.md)
