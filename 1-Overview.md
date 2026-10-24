# Overview

*Checked against `main` @ `57a3af6` (0.3.0).*

<details>
<summary>Relevant source files</summary>

- [README.md](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1)
- [AGENTS.md](https://github.com/Limen-Neural/brainstem-daemon/blob/main/AGENTS.md?plain=1)
- [src/lib.rs](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/lib.rs)
- [Cargo.toml](https://github.com/Limen-Neural/brainstem-daemon/blob/main/Cargo.toml)

</details>

*Written from `main` @ `57a3af6` (0.3.0).*

`brainstem-daemon` is a headless, **inference-only** spiking-neural-network runtime written in Rust ([README.md:11-14](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L11-L14)). It owns one `neuromod::SpikingNetwork` (`neuromod` 0.7.0) with `lif_count` LIF and `izh_count` Izhikevich neurons, and steps it at `tick_rate_hz` on whatever stimuli and neuromodulators arrive. Spikes go out through a pluggable sink. Training lives in `plasticity-lab`. Live restore freezes R-STDP (`reward_lr = 0`) so the daemon cannot retrain the loaded model ([2.4](2.4-Checkpoint-Loading-and-Model-Provenance)).

| | |
|---|---|
| Crate / binary | `brainstem-daemon` / `brainstem-daemon` (`src/bin/brainstem_daemon.rs`) |
| Version | 0.3.0 in `Cargo.toml`; **not on crates.io**, no git tag or release |
| Toolchain | Rust 1.99.0, edition 2024 |
| Features | `default = []` (stub backend), `corpus-ipc` (ZeroMQ SUB/PUB via `corpus-ipc` 0.1.0 and `zmq` 0.10) |

## Role in the Limen-Neural stack

`thalamic-relay`, `corpus-ipc`, and `brainstem-daemon` are separate repositories and separate failure domains ([README.md:28-57](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L28-L57)):

- **thalamic-relay** owns sensory collection and hardware safety (NVML/GPU and CPU telemetry, thermal/power thresholds, GPU power-limit actuation). It keeps protecting the machine when Brainstem restarts.
- **corpus-ipc** is the published wire/schema crate (`StimulusBatch`, `IpcMessage`, …). It has no `SpikingNetwork` and no hardware safety.
- **brainstem-daemon** owns checkpoint restore and validation, the fixed-rate tick, stimulus/modulator ingress, spike egress, and runtime health.

Downstream, the README names `silicon-bridge` as a consumer of the ZeroMQ PUB spike stream when `corpus-ipc` is enabled. The daemon does not know what it does with the spikes ([README.md:438](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L438)).

```mermaid
graph LR
    TR["thalamic-relay (sensory + safety)"] -->|"IpcMessage::Stimuli / Neuromodulators (JSON over ZMQ SUB)"| BD["brainstem-daemon"]
    BD -->|"IpcMessage::Spikes (JSON over ZMQ PUB, loopback by default)"| SB["silicon-bridge and other subscribers"]
    CI["corpus-ipc 0.1 (types and schema)"] -.->|"crate dependency"| BD
    CI -.->|"crate dependency"| TR
    BD --> SN["neuromod 0.7 SpikingNetwork"]
```

## Design constraints

- **Inference only.** No optimisers or gradient code. R-STDP `reward_lr` is frozen on live restore.
- **Fail closed.** Live mode (the default) refuses to tick unless a validated Spikenaut Distill sidecar restored into a network whose dimensions match the config. There is no fallback to a blank network. Non-finite ingress is rejected before `step` ([2.3.3](2.3.3-Non-Finite-Ingress-Rejection)).
- **Bounded everything.** Class-isolated ingress queues with explicit overflow policies; rate-limited diagnostics; a finite PUB `SNDHWM` and `LINGER`; bounded shutdown.
- **Separate failure domains.** Hardware safety stays in `thalamic-relay`.

More on this: [1.1 Project Purpose and Design Constraints](1.1-Project-Purpose-and-Design-Constraints).

## Crate layout

Ten public modules ([src/lib.rs:6-15](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/lib.rs#L6-L15)): `backend`, `checkpoint`, `config`, `control`, `daemon`, `health`, `ingress`, `logging`, `registry`, `runtime`. `config` and `logging` are new in 0.3.0. See [1.3 Library API Surface](1.3-Library-API-Surface-srclibrs) and [2. Architecture](2-Architecture).

```mermaid
graph TD
    BIN["src/bin/brainstem_daemon.rs"] --> CFG["config::DaemonConfig::load"]
    BIN --> LOG["logging::resolve_filter"]
    BIN --> CK["checkpoint::restore_network"]
    BIN --> BD["daemon::BrainstemDaemon"]
    BD --> TICK["daemon::run_tick"]
    TICK --> ING["ingress::BoundedIngress"]
    TICK --> BK["backend::StimulusSource / SpikeSink"]
    TICK --> H["health::HealthHandle"]
    BD --> CTL["control::serve_listener"]
    BD --> REG["registry::ServiceRegistry"]
```

## Child pages

- [1.1 Project Purpose and Design Constraints](1.1-Project-Purpose-and-Design-Constraints)
- [1.2 Changelog and Version History](1.2-Changelog-and-Version-History)
- [1.3 Library API Surface (src/lib.rs)](1.3-Library-API-Surface-srclibrs)
