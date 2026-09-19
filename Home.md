# brainstem-daemon

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/brainstem-daemon?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**High-performance spiking neural-network runtime written in Rust.**

**Version:** 0.1.2 | **Edition:** 2024 | **License:** MIT OR Apache-2.0

`brainstem-daemon` is the **headless inference process** for the Limen SNN stack: it loads a TOML config, steps a `neuromod::SpikingNetwork` on a fixed tick, ingests stimuli through a pluggable backend, and publishes spikes. Training and weight optimization live in **`plasticity-lab`** — this crate is inference-only.

## What This Crate Covers

- Library: `BrainstemDaemon`, `DaemonConfig`, config-driven `ServiceRegistry`
- Pluggable I/O: `StimulusSource` / `SpikeSink` / `BackendPair` (local types)
- Default **stub** backend (no `libzmq`; core builds and tests stay pure Rust)
- Optional **`corpus-ipc`** feature: ZeroMQ PUB/SUB via `corpus-ipc` + `zmq`
- Binary: **`brainstem-daemon`** — thin CLI wrapper over the library (renamed from `soma-daemon` in #37)
- Dual Docker targets (`core` / `full`) and GitHub Actions CI

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Full page map of this wiki |
| [Getting Started](Getting-Started) | Build, config, run, feature flags |
| [Project Structure](Project-Structure) | Layout, modules, Cargo features |
| [Architecture](Architecture) | Runtime model and tick pipeline |
| [Configuration](Configuration) | TOML fields, paths, validation |
| [Backend I/O](Backend-IO) | Traits, stub, ZMQ implementations |
| [Service Registry](Service-Registry) | Named services, enable/disable |
| [Tick Loop](Tick-Loop) | Ingress → decode → step → emit |
| [Public API](Public-API) | Exported library surface |
| [brainstem-daemon Binary](brainstem-daemon-Binary) | CLI, graceful shutdown, env vars, systemd notes |
| [Docker](Docker) | Multi-stage `core` / `full` images |
| [CI and Quality](CI-and-Quality) | GitHub Actions, local gates |
| [Testing](Testing) | Unit tests and backend coverage |
| [Role and Boundaries](Role-and-Boundaries) | Ownership matrix vs sibling repos |
| [Glossary](Glossary) | Terms and constants |

## Ecosystem Role

| Layer | Responsibility | Entity |
|-------|----------------|--------|
| **Encoding** | Continuous → spikes | axon-encoder |
| **Reservoir / cortex (GPU)** | Large LSM | LiquidCortex.jl |
| **SNN core library** | LIF / Izhikevich network + neuromodulators | neuromod |
| **Headless runtime** | Tick loop, config, ingress/egress | **brainstem-daemon** |
| **IPC fabric** | ZMQ spine, message types | corpus-ipc (optional dep) |
| **Critic / modulators** | Upstream dopamine etc. | limbic-critic (via ingress) |
| **Downstream consumers** | Spike stream consumers | silicon-bridge, others |
| **Training** | Plasticity / weight ops | plasticity-lab |

## Quick Commands

```bash
cargo build --release --bin brainstem-daemon
cargo test --all-features
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --check
```

Default (no features) uses the **stub** backend. Enable ZeroMQ with `--features corpus-ipc` (needs `libzmq3-dev` / vendored zmq as appropriate). The daemon shuts down gracefully on **SIGINT** (all platforms) and **SIGTERM** (Unix): the tick loop breaks, then the sink is flushed and the source shut down.

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: 2026-09-18*
*Updated by: Devin (Cognition)*
*Package tip reference: `45beb52` (main)*

*Devin DeepWiki: [brainstem-daemon](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/brainstem-daemon?branch=main) @ `45beb52`*

## Devin DeepWiki mirror

Mirrored from **Devin DeepWiki** (generated 2026-09-19, commit `45beb52`, branch `main`) by **Devin (Cognition)**.

- [1. Overview](deepwiki/1-Overview)
- [1.1. Project Purpose and Design Constraints](deepwiki/1.1-Project-Purpose-and-Design-Constraints)
- [1.2. Changelog and Version History](deepwiki/1.2-Changelog-and-Version-History)
- [1.3. Library API Surface (src/lib.rs)](deepwiki/1.3-Library-API-Surface-srclibrs)
- [2. Architecture](deepwiki/2-Architecture)
- [2.1. BrainstemDaemon and the Tick Loop](deepwiki/2.1-BrainstemDaemon-and-the-Tick-Loop)
- [2.2. Backend Abstraction Layer](deepwiki/2.2-Backend-Abstraction-Layer)
- [2.3. Bounded Ingress Subsystem](deepwiki/2.3-Bounded-Ingress-Subsystem)
- [2.3.1. Message Classes, Queues, and Overflow Policies](deepwiki/2.3.1-Message-Classes-Queues-and-Overflow-Policies)
- [2.3.2. corpus-ipc Ingress Validation](deepwiki/2.3.2-corpus-ipc-Ingress-Validation)
- [2.4. Checkpoint Loading and Model Provenance](deepwiki/2.4-Checkpoint-Loading-and-Model-Provenance)
- [2.5. Health State Machine](deepwiki/2.5-Health-State-Machine)
- [2.6. Control Surface and Metrics Endpoints](deepwiki/2.6-Control-Surface-and-Metrics-Endpoints)
- [2.7. Service Registry](deepwiki/2.7-Service-Registry)
- [3. brainstem-daemon Binary](deepwiki/3-brainstem-daemon-Binary)
- [3.1. Entry Point and Initialization Sequence](deepwiki/3.1-Entry-Point-and-Initialization-Sequence)
- [3.2. Configuration Reference (DaemonConfig)](deepwiki/3.2-Configuration-Reference-DaemonConfig)
- [3.3. IPC Interface (corpus-ipc and ZeroMQ)](deepwiki/3.3-IPC-Interface-corpus-ipc-and-ZeroMQ)
- [4. Testing and Fault Injection](deepwiki/4-Testing-and-Fault-Injection)
- [4.1. Deterministic Runtime Harness](deepwiki/4.1-Deterministic-Runtime-Harness)
- [4.2. Thalamic Integration Smoke Test](deepwiki/4.2-Thalamic-Integration-Smoke-Test)
- [4.3. Module Test Suites (health, ingress, checkpoint)](deepwiki/4.3-Module-Test-Suites-health-ingress-checkpoint)
- [5. Build, Deployment, and Infrastructure](deepwiki/5-Build-Deployment-and-Infrastructure)
- [5.1. Cargo Manifest, Profiles, and Feature Flags](deepwiki/5.1-Cargo-Manifest-Profiles-and-Feature-Flags)
- [5.2. Docker Build and Containerization](deepwiki/5.2-Docker-Build-and-Containerization)
- [5.3. CI/CD Pipelines and Code Quality](deepwiki/5.3-CICD-Pipelines-and-Code-Quality)
- [5.4. Local Review Gate and Contributor Workflow](deepwiki/5.4-Local-Review-Gate-and-Contributor-Workflow)
- [5.5. systemd Deployment and SELinux](deepwiki/5.5-systemd-Deployment-and-SELinux)
- [6. Glossary](deepwiki/6-Glossary)
