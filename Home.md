# brainstem-daemon

![Banner](images/banner.jpg)

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/brainstem-daemon?branch=main)

**Headless, inference-only spiking-neural-network runtime in Rust. It restores a validated Spikenaut checkpoint, then drives a fixed-rate `SpikingNetwork` tick loop behind bounded, fail-closed ingress, a health state machine, an optional HTTP control surface, and pluggable stub / ZeroMQ (`corpus-ipc`) backends.**

| | |
|--|--|
| **Version** | **0.3.0** (`Cargo.toml`). **Not on crates.io:** the crates.io API returns "crate `brainstem-daemon` does not exist" (checked 2026-10-22). |
| **Tip (main)** | [`d979e27`](https://github.com/Limen-Neural/brainstem-daemon/commit/d979e27), *LIM-1457: Secondary usefulness experiment (independent replication of #70) (#96)* |
| **Latest git tag / release** | **None.** The repository has no git tags and no GitHub releases. |
| **MSRV / Edition** | **Rust 1.99.0** (`rust-version`, `rust-toolchain.toml`, CI) / 2024 |
| **Features** | `default = []` (stub backend), `corpus-ipc` (optional `corpus-ipc` 0.1.0 with `zmq`, plus optional `zmq` 0.10) |
| **Key dependencies** | `neuromod = "0.7.0"` (lock: 0.7.0), `tokio` 1, `tracing` / `tracing-subscriber`, `sha2` 0.11 |
| **License** | MIT OR Apache-2.0 |
| **Repo** | https://github.com/Limen-Neural/brainstem-daemon |

> [!NOTE]
> **Updated 2026-10-26 to main @ `9a191be`.** Live mode now has a supported checkpoint ([#105](https://github.com/Limen-Neural/brainstem-daemon/pull/105), closes #82): a committed synthetic sidecar, `tests/fixtures/live/snn_model.json` (16 LIF × 16 channels, no `output_weights`, not a trained model), with provenance and SHA-256 in `tests/fixtures/live/MANIFEST.md`. `tests/live_fixture.rs` runs live restore, input, ticks, spike output, and shutdown on it through the public API, and the packaged-release gate now starts the installed daemon in live mode on the packaged copy and requires `/readyz` and a clean SIGTERM exit. No runtime change. See [2.4](2.4-Checkpoint-Loading-and-Model-Provenance#committed-live-fixture-105) and [5.6](5.6-Packaged-Release-Qualification).

> [!NOTE]
> **Earlier on 2026-10-26, main @ `effe295`.** Packaging only ([#104](https://github.com/Limen-Neural/brainstem-daemon/pull/104)). The crate `exclude` list now also drops `.agents/` and the committed `experiments/usefulness/results/` evidence, and the packaged-release gate rejects those paths too. The MSRV was already 1.99.0 since #102, so despite the PR title nothing about the toolchain changed. `REPORT.md` now links to the results on GitHub, since they no longer ship in the archive. No runtime change. See [5.1](5.1-Cargo-Manifest-Profiles-and-Feature-Flags) and [5.6](5.6-Packaged-Release-Qualification).

> [!NOTE]
> **Updated 2026-10-25 to main @ `d979e27`.**
> - **Secondary usefulness experiment** ([#96](https://github.com/Limen-Neural/brainstem-daemon/pull/96)). `experiments/usefulness-secondary/` is an independent replication of the #70 experiment with its own pre-registered protocol, synthetic untrained fixture, workload, and `usefulness_secondary_*` drivers, measured on Rust 1.99.0 / `neuromod` 0.7.0. All 18 gates pass and it reaches the same decision as the primary; it also reports that nominal `tempo` cuts input drive to 10%. No runtime change. See [4.5](4.5-Usefulness-Experiment#secondary-replication-experimentsusefulness-secondary-96).

> [!NOTE]
> **Updated 2026-10-24 to main @ `35090db`.**
> - **MSRV 1.99.0** (#102). Rust 1.98.1 became 1.99.0 in `Cargo.toml`, `rust-toolchain.toml`, CI, the package gate, `Dockerfile`, `.devin/blueprint.yaml`, the usefulness runner, and the docs, matching axon-encoder, synaptic-wiring, and corpus-ipc `main`. A 1.98.x toolchain can no longer build the crate. See [5.4](5.4-Local-Review-Gate-and-Contributor-Workflow#msrv-pin-synchronization-rule-across-files).
> - **libzmq alignment fix.** New `.cargo/config.toml` builds the bundled libzmq with `HAVE_POSIX_MEMALIGN` and a 64-byte cache line on x86_64/aarch64 Linux and macOS, fixing a `corpus-ipc` SIGSEGV under Ubuntu 26.04's x86-64-v3 GCC. External dependents must set the same flags. See [5.1](5.1-Cargo-Manifest-Profiles-and-Feature-Flags#libzmq-alignment-defines-cargoconfigtoml).
> - The usefulness runner now uses 1.99.0, but the committed results still come from the 1.98.1 run ([4.5](4.5-Usefulness-Experiment)). Checkpoint test fixtures clear stale directories first. No runtime change.

> [!NOTE]
> **Updated 2026-10-22 to main @ `6bf26dc`.**
> - **Usefulness experiment** (#94, issue #70, LIM-1457). `experiments/usefulness/` holds a pre-registered comparison of the daemon with a direct-engine baseline on a synthetic, untrained 16-neuron fixture, plus two `corpus-ipc` example drivers. The committed run passed every check: spike output equals the baseline and an independent reference on all 20,000 ticks, daemon-live p99 is about 3 µs per tick, and all 200 ZeroMQ pulses arrived through the real binary. It is not release qualification. See [4.5](4.5-Usefulness-Experiment).
> - `CLAUDE.md` (#97) is excluded from the crate and from Codacy. Dependabot bumped `tokio` (1.53.3), `serde`, `serde_json`, `anyhow`, and the pinned `actions/checkout` (v7.0.1), `actions/cache` (v6.1.0), and `actions/upload-artifact` (v7.0.2) SHAs in CI. No runtime change.

> [!NOTE]
> **Updated 2026-10-16 to main @ `8c3c1f8`.**
> - **neuromod 0.7.0** (#95, LIM-1509). The pin moved from crates.io `0.6.0` to `0.7.0` (Cargo range `>=0.7.0, <0.8.0`). `SpikingNetwork::step(stimuli, &modulators)` is unchanged, and the daemon does not match `StepError` exhaustively, so the tick path did not change. Live restore still sets `reward_lr = 0` and still rejects sidecars that carry `output_weights`. See [5.1](5.1-Cargo-Manifest-Profiles-and-Feature-Flags#dependencies-and-crate-ecosystem).
> - **Dependabot** (`da8a040`, #84). Weekly `cargo`, `github-actions`, and `docker` update PRs; the `rust` base image is left to the manual MSRV bump. See [5.3](5.3-CICD-Pipelines-and-Code-Quality#dependency-updates-dependabot).
> - **One config gate** (`078e839` to `dff30b0`). `DaemonConfig::validate()` now runs in `load`, every constructor, and `restore_network`, before any checkpoint read or socket. It adds checks for zero or oversized dimensions (`MAX_NETWORK_INPUTS` = 1,048,576), `channels <= ingress.max_payload_len`, `control_bind` and PUB bind-host syntax. The binary exits 1 with the field name. See [3.2](3.2-Configuration-Reference-DaemonConfig#validation).
> - **PUB release qualification** (#77). A Linux-only test launches the real binary and checks clean SIGTERM/SIGINT exit and port release; sink tests now cover failed sends, finite-linger teardown, and exact wire bytes. See [3.4](3.4-PUB-Egress-Lifecycle-Bind-Defaults-and-Loss-Semantics) and [4.4](4.4-Non-Finite-Ingress-and-PUB-Regression-Tests).
> - The README systemd unit gained `RestartSec=5s` and a start limit of 3 per 60 s ([5.5](5.5-systemd-Deployment-and-SELinux)).

> [!IMPORTANT]
> **Wiki refreshed to main @ `57a3af6` (0.3.0).** The previous wiki was a DeepWiki mirror of `45beb52` (2026-09-18). This refresh is written from the code. Where DeepWiki or Notion disagree, the code wins.
> - **Config moved to `src/config.rs`** (#76). `DaemonConfig`, `RuntimeMode`, `DaemonConfig::load`, PUB socket validation, and `pub_endpoint` now live in the new `config` module. `brainstem_daemon::daemon` re-exports them, so old paths still compile. See [3.2](3.2-Configuration-Reference-DaemonConfig).
> - **Bounded ZeroMQ PUB egress** (#74). New keys `spine_pub_bind_host` (default `127.0.0.1`, loopback instead of all interfaces), `spine_pub_sndhwm` (1000, must be > 0), `spine_pub_linger_ms` (0, must be >= 0), and `spine_pub_send_empty_batches` (true). `ZmqSpikeSink` now counts `attempted` / `suppressed` / `failed` sends in `SinkSendStats`. Subscriber-side loss is documented as unobservable. IPv6 bind hosts are bracketed. See [3.4](3.4-PUB-Egress-Lifecycle-Bind-Defaults-and-Loss-Semantics).
> - **Fail-closed non-finite ingress** (#72, #73, LIM-1322 / #66). `NaN` / `±Inf` in stimuli or modulators is rejected before `SpikingNetwork::step` on every path. There are two gates in `run_tick` (backend packet, drained packet) and a held-modulator guard in `ZmqStimulusSource`. Each rejection is counted once, with a stable rate-limiter key. See [2.3.3](2.3.3-Non-Finite-Ingress-Rejection).
> - **Logging and tick diagnostics** (#64, #65). `log_level` must be one of `error|warn|info|debug|trace`. A valid `RUST_LOG` overrides it; an invalid one prints one diagnostic and falls back. Repeated tick warnings go through `OccurrenceLimiter` (every 1,000 occurrences **and** at least 1 s apart). A 60 s heartbeat logs the counters. `RuntimeStats` gained five counters and is now `#[non_exhaustive]`. See [2.8](2.8-Logging-and-Tick-Diagnostics).
> - **Packaged-release qualification in CI** (`57a3af6`). A fourth CI job, `packaged release (ubuntu)`, runs `.github/scripts/qualify-package.py` against the `.crate` archive. It checks contents, builds and tests the extracted crate, runs strict rustdoc, does isolated `cargo install` plus a CLI and signal smoke, builds an external consumer, and runs `cargo publish --dry-run`. Evidence is kept for 90 days. See [5.6](5.6-Packaged-Release-Qualification).
> - The changelog's `[0.3.0] - 2026-09-18` section is still marked *pending crates.io publication*. `cargo publish`, a tag, and a GitHub release have not happened. See [1.2](1.2-Changelog-and-Version-History).

## Start here

| Section | What's inside |
|---------|---------------|
| [1. Overview](1-Overview) | What the daemon is, where it sits in the Limen-Neural stack, design constraints, changelog, public API |
| [2. Architecture](2-Architecture) | Tick loop, backends, bounded ingress, non-finite rejection, checkpoints, health, control surface, registry, logging |
| [3. brainstem-daemon Binary](3-brainstem-daemon-Binary) | CLI, startup order, `DaemonConfig` reference, ZeroMQ IPC, PUB egress lifecycle |
| [4. Testing and Fault Injection](4-Testing-and-Fault-Injection) | Deterministic harness, Thalamic smoke test, module suites, non-finite and PUB regression tests, usefulness experiment |
| [5. Build, Deployment, and Infrastructure](5-Build-Deployment-and-Infrastructure) | Cargo manifest, Docker, CI, review gate, systemd, packaged-release qualification |
| [6. Glossary](6-Glossary) | Terms, constants, and abbreviations |

<details>
<summary><b>Full index</b> (35 pages)</summary>

- [1. Overview](1-Overview)
- [1.1. Project Purpose and Design Constraints](1.1-Project-Purpose-and-Design-Constraints)
- [1.2. Changelog and Version History](1.2-Changelog-and-Version-History)
- [1.3. Library API Surface (src/lib.rs)](1.3-Library-API-Surface-srclibrs)
- [2. Architecture](2-Architecture)
- [2.1. BrainstemDaemon and the Tick Loop](2.1-BrainstemDaemon-and-the-Tick-Loop)
- [2.2. Backend Abstraction Layer](2.2-Backend-Abstraction-Layer)
- [2.3. Bounded Ingress Subsystem](2.3-Bounded-Ingress-Subsystem)
- [2.3.1. Message Classes, Queues, and Overflow Policies](2.3.1-Message-Classes-Queues-and-Overflow-Policies)
- [2.3.2. corpus-ipc Ingress Validation](2.3.2-corpus-ipc-Ingress-Validation)
- [2.3.3. Non-Finite Ingress Rejection](2.3.3-Non-Finite-Ingress-Rejection) *(new)*
- [2.4. Checkpoint Loading and Model Provenance](2.4-Checkpoint-Loading-and-Model-Provenance)
- [2.5. Health State Machine](2.5-Health-State-Machine)
- [2.6. Control Surface and Metrics Endpoints](2.6-Control-Surface-and-Metrics-Endpoints)
- [2.7. Service Registry](2.7-Service-Registry)
- [2.8. Logging and Tick Diagnostics](2.8-Logging-and-Tick-Diagnostics) *(new)*
- [3. brainstem-daemon Binary](3-brainstem-daemon-Binary)
- [3.1. Entry Point and Initialization Sequence](3.1-Entry-Point-and-Initialization-Sequence)
- [3.2. Configuration Reference (DaemonConfig)](3.2-Configuration-Reference-DaemonConfig)
- [3.3. IPC Interface (corpus-ipc and ZeroMQ)](3.3-IPC-Interface-corpus-ipc-and-ZeroMQ)
- [3.4. PUB Egress Lifecycle, Bind Defaults, and Loss Semantics](3.4-PUB-Egress-Lifecycle-Bind-Defaults-and-Loss-Semantics) *(new)*
- [4. Testing and Fault Injection](4-Testing-and-Fault-Injection)
- [4.1. Deterministic Runtime Harness](4.1-Deterministic-Runtime-Harness)
- [4.2. Thalamic Integration Smoke Test](4.2-Thalamic-Integration-Smoke-Test)
- [4.3. Module Test Suites (health, ingress, checkpoint)](4.3-Module-Test-Suites-health-ingress-checkpoint)
- [4.4. Non-Finite Ingress and PUB Regression Tests](4.4-Non-Finite-Ingress-and-PUB-Regression-Tests)
- [4.5. Usefulness Experiment](4.5-Usefulness-Experiment) *(new)*
- [5. Build, Deployment, and Infrastructure](5-Build-Deployment-and-Infrastructure)
- [5.1. Cargo Manifest, Profiles, and Feature Flags](5.1-Cargo-Manifest-Profiles-and-Feature-Flags)
- [5.2. Docker Build and Containerization](5.2-Docker-Build-and-Containerization)
- [5.3. CI/CD Pipelines and Code Quality](5.3-CICD-Pipelines-and-Code-Quality)
- [5.4. Local Review Gate and Contributor Workflow](5.4-Local-Review-Gate-and-Contributor-Workflow)
- [5.5. systemd Deployment and SELinux](5.5-systemd-Deployment-and-SELinux)
- [5.6. Packaged Release Qualification](5.6-Packaged-Release-Qualification) *(new)*
- [6. Glossary](6-Glossary)

</details>

---

*Last refreshed: 2026-10-25 by Wiki Keeper (Grok Bot), written from `main` @ `d979e27`.*
