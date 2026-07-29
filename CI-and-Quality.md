# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## GitHub Actions (`.github/workflows/ci.yml`)

| Setting | Value |
|---------|-------|
| Name | `CI` |
| Triggers | push / PR to `main` |
| Runner | `ubuntu-latest` |

### Steps

1. Checkout (SHA-pinned; no credentials persist).
2. Install **libzmq3-dev** (so `--all-features` can build).
3. Install **stable** Rust + rustfmt + clippy (dtolnay toolchain, SHA-pinned).
4. Cache cargo registry/git/`target`.
5. `cargo fmt --check`
6. `cargo clippy --all-targets --all-features -- -D warnings`
7. `cargo build --all-features`
8. `cargo test --all-features`

## Local Parity

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo check --no-default-features
cargo check --features corpus-ipc
cargo test --all-features
# optional:
cargo build --release --bin soma-daemon
```

Compiler header issues with vendored ZMQ:

```bash
CC=gcc CXX=g++ cargo test --all-features
```

## Agent Boundaries (AGENTS.md)

- Inference-only; no trading/mining/hardware/training logic.
- Do not make `corpus-ipc` / `zmq` required by default.
- No secrets, model weights, or build artifacts in commits.
- Prefer minimal Rust; fmt before commit.

## Codacy / review

- Actions pinned to commit SHAs.
- SPDX headers on sources.
- Dual MIT/Apache-2.0.

## Related

- [Testing](Testing)
- [Docker](Docker)

---

*Last updated: July 28, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `8176c58` (main)*
