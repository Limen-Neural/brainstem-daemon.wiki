# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*
*Refreshed 2026-09-16 by KAI @ `45beb52`*

## GitHub Actions (`.github/workflows/ci.yml`)

| Setting | Value |
|---------|-------|
| Name | `CI` |
| Triggers | push / PR to `main` |
| Toolchain | Rust **1.97.1** (pinned; matches `rust-toolchain.toml` and `rust-version`) |

### Jobs

| Job | Runner | Features | Commands |
|-----|--------|----------|----------|
| `rustfmt` | `ubuntu-latest` | n/a | `cargo fmt --check` |
| `stub` | `ubuntu-latest`, `macos-latest`, `windows-latest` | default (empty) | `cargo clippy --locked --all-targets -- -D warnings`, `cargo build --locked`, `cargo test --locked` (#49) |
| `corpus-ipc` | `ubuntu-latest` | `--all-features` (enables optional `zmq` dep) | clippy, build, test |

The `corpus-ipc` job installs `libzmq3-dev` first. macOS and Windows skip
`corpus-ipc`: the GitHub-hosted images do not provide system `libzmq`, and
installing it would make the portable stub matrix depend on optional native
deps (`docs/ci.md`).

**Static analysis:** DeepSource Rust + secrets analyzers are enabled via
`.deepsource.toml` (#44). The Qodana workflow was removed after the Qodana
Cloud membership expired (#38); there is no Qodana config in this repo.

## Local Parity

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo check --no-default-features
cargo check --features corpus-ipc
cargo test --all-features
# optional:
cargo build --release --bin brainstem-daemon
```

Compiler header issues with vendored ZMQ:

```bash
CC=gcc CXX=g++ cargo test --all-features
```

The human checklist is in `REVIEW.md` (added #33 as a local quality gate).

## Agent Boundaries (AGENTS.md)

- Inference-only; no trading/mining/hardware/training logic.
- Do not make `corpus-ipc` / `zmq` required by default.
- No secrets, model weights, or build artifacts in commits.
- Prefer minimal Rust; fmt before commit.

## Related

- [Testing](Testing)
- [Docker](Docker)

---

*Last updated: 2026-09-18*
*Updated by: Devin (Cognition)*
*Package tip reference: `45beb52` (main)*
