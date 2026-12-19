# Contributing to windlass-rs

Thanks for helping! These are the defaults for every repository in the
organization. **Read the repository's own `CONTRIBUTING.md` first**: it has
the setup, the architecture notes and the exact checks (for Dispatcher,
[CONTRIBUTING.md](https://github.com/windlass-rs/dispatcher/blob/main/CONTRIBUTING.md)
and [ARCHITECTURE.md](https://github.com/windlass-rs/dispatcher/blob/main/ARCHITECTURE.md)).

## Pull requests

- **Small and focused.** One change per pull request is the easiest to review
  and merge. For a larger change, open an issue first so we can agree on the
  approach.
- **Title it as a [Conventional Commit](https://www.conventionalcommits.org/).**
  Pull requests are squash-merged and the title becomes the commit on `main`,
  from which releases and changelogs are generated: `feat: ...`, `fix: ...`,
  `docs: ...`, `refactor: ...`, `perf: ...`, `test: ...`, `ci: ...`,
  `build: ...` or `chore: ...`, with an optional scope
  (`fix(browser): keep cookies on reload`) and `!` for a breaking change.
- **Don't bump versions or edit changelogs.** The release pull request does.

## Before you push

For the Rust repositories, run all three; CI runs the same:

```sh
cargo fmt --all
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

Tests never touch your real keychain or network.

## Authorship

By submitting a contribution you confirm that you wrote it, or otherwise have
the right to submit it, and that it may be distributed under the project's
license (MIT OR Apache-2.0), in the spirit of the
[Developer Certificate of Origin](https://developercertificate.org/). If you
used tools (including AI assistants) to help, you are still the author: you've
read it, you understand it, and you can answer for it in review.

## Conduct

Everyone taking part follows the
[code of conduct](https://github.com/windlass-rs/.github/blob/main/CODE_OF_CONDUCT.md).
Security problems go through private reporting, not issues: see
[SECURITY.md](https://github.com/windlass-rs/.github/blob/main/SECURITY.md).
