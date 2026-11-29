# Contributing to vynkor-core

This is the default guide for every `vynkor-core` repository that does not
ship its own. The full rules live in the kernel repo:

- **Codebase rules** (dumb core, where changes belong, proto changes, setup):
  [vynkor/CONTRIBUTING.md](https://github.com/vynkor-core/vynkor/blob/develop/CONTRIBUTING.md)
- **Process** (branches, commits, PR template, verification, merge order):
  [vynkor/docs/ENGINEERING_WORKFLOW.md](https://github.com/vynkor-core/vynkor/blob/develop/docs/ENGINEERING_WORKFLOW.md)

## The short version

- Branch from the repo's default branch: `develop` for vynkor, vynkor-manager,
  vynkor-plugins and vynkor-wire; `main` for the others. Never commit to it
  directly. Branch names use the commit type: `feat/…`, `fix/…`, `docs/…`,
  `ci/…`, `chore/…`.
- Conventional commits; the body explains **why**.
- One change = one PR. A change spanning repos is one PR per repo, each linking
  the others; merge in dependency order (wire → SDKs → kernel / plugins).
- Fill in the PR template, including **Not verified**.
- CI must be green: tests, `clippy -D warnings` and `fmt --check` for Rust
  repos; each repo's own test targets for C++, Python and Android.
- Open an issue first for proto changes, plugin lifecycle, anything cross-SDK
  or a hot path (IPC, event bus, router).
- Security issues: use [security advisories](https://github.com/vynkor-core/vynkor/security/advisories/new),
  not public issues.
