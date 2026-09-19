# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Requirements

| Requirement | Detail |
|-------------|--------|
| **Rust** | Stable toolchain; crate uses **edition 2024** |
| **System (ZMQ path)** | `libzmq3-dev` (or equivalent) when building with `corpus-ipc` |
| **Default path** | No ZeroMQ required — stub backend only |

If `--all-features` fails to find C++ standard headers when building vendored ZMQ:

```bash
CC=gcc CXX=g++ cargo build --all-features
```

## Clone and Build

```bash
git clone https://github.com/Limen-Neural/brainstem-daemon.git
cd brainstem-daemon

# Core (stub backend)
cargo build --release --bin brainstem-daemon

# Full (ZMQ + corpus-ipc)
cargo build --release --bin brainstem-daemon --features corpus-ipc
```

Binary: `target/release/brainstem-daemon`.

## Minimal Config

Default path on Linux: `~/.config/soma/daemon.toml` (via `dirs::config_dir()`). Override with `--config`.

```toml
lif_count      = 16
izh_count      = 5
channels       = 16
tick_rate_hz   = 1000
log_level      = "info"
spine_sub_port = 5555
spine_pub_port = 5556
model_path     = "~/models/soma16.mem"

[[services]]
name = "telemetry"
enabled = true

[[services]]
name = "critic-ipc"
enabled = true
```

See [Configuration](Configuration) for field semantics and validation.

## Run

```bash
# Default config path
./target/release/brainstem-daemon

# Explicit config
./target/release/brainstem-daemon --config /path/to/daemon.toml
```

Logs:

- Stub build: `🔌 Using stub backend (corpus-ipc disabled)`
- Feature build: `📡 Using ZMQ corpus-ipc backend (spine ports active)`

Stop with **Ctrl+C** (graceful: flush sink, shutdown source).

## Library Quick Start (stub)

```rust
use brainstem_daemon::{BackendPair, BrainstemDaemon, DaemonConfig};
// Prefer fallible constructors for user-provided config:
// let daemon = BrainstemDaemon::try_with_backend(cfg, BackendPair::stub())?;
```

`BrainstemDaemon::new` / `with_backend` always use the **stub** for library defaults (even if `corpus-ipc` is compiled in). The **binary** builds the real ZMQ pair when the feature is on.

## Local Quality Bar

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo check --no-default-features
cargo check --features corpus-ipc
cargo test --all-features
```

## Next Steps

- [Architecture](Architecture)
- [Backend I/O](Backend-IO)
- [brainstem-daemon Binary](brainstem-daemon-Binary)
- [Role and Boundaries](Role-and-Boundaries)

---

*Last updated: 2026-09-18*
*Updated by: Devin (Cognition)*
*Package tip reference: `45beb52` (main)*
