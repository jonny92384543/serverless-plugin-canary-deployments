# Contributing Guide (`CONTRIBUTING.md`)

Thank you for helping maintain `serverless-plugin-canary-deployments`!

## Proposing Changes

1. For bugs or proposals, open an issue first in [this tracker](https://github.com/jonny92384543/serverless-plugin-canary-deployments/issues) to align on scope.
2. Fork the repository, create a branch from `master`, and open a Pull Request against `master`.

## Guidelines

- **No package rename or scope change:** Do not rename the package (`serverless-plugin-canary-deployments`) or add a scope in `package.json`; direct import compatibility must be preserved.
- **Tests required:** Any Pull Request with code changes must include tests covering the fix or expected behavior and pass `npm test`.
- **Commit messages:** Follow **Conventional Commits** (e.g., `fix: ...`, `docs: ...`, `test: ...`, `chore: ...`).
