# Architecture

*Checked against `main` @ `dff30b0` (0.3.0).*

<details>
<summary>Relevant source files</summary>

- [src/lib.rs](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/lib.rs)
- [src/daemon.rs](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/daemon.rs)
- [src/config.rs](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/config.rs)
- [src/backend.rs](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/backend.rs)
- [src/ingress/mod.rs](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/ingress/mod.rs)
- [src/logging.rs](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/logging.rs)
- [src/bin/brainstem_daemon.rs](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs)

</details>

*Written from `main` @ `57a3af6` (0.3.0).*

`brainstem-daemon` is a library plus a thin binary. The library owns one job: restore a `neuromod::SpikingNetwork`, then step it at a fixed rate on whatever stimuli arrive. I/O sits behind two traits, so the same tick loop runs on an in-memory stub or on ZeroMQ (`corpus-ipc` feature). Everything that can feed a tick goes through bounded, class-isolated queues. A health state machine reports liveness and readiness.

## Subsystems

| Module | Main entities | Responsibility |
|:---|:---|:---|
| [`config`](3.2-Configuration-Reference-DaemonConfig) *(new in #76)* | `DaemonConfig`, `RuntimeMode`, `DaemonConfig::load`, `pub_endpoint` | TOML schema, serde defaults, load-time validation of `log_level` and PUB socket options ([src/config.rs:30-172](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/config.rs#L30-L172)) |
| [`daemon`](2.1-BrainstemDaemon-and-the-Tick-Loop) | `BrainstemDaemon`, `RuntimeStats`, `run_tick` | Construction, startup gates, the Tokio tick loop, shutdown, counters, rate-limited diagnostics ([src/daemon.rs:62-1043](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/daemon.rs#L62-L1043)) |
| [`backend`](2.2-Backend-Abstraction-Layer) | `StimulusSource`, `SpikeSink`, `BackendPair`, `IngressPacket`, `SpikeEvent` | Pluggable I/O. Stub types are always built; `ZmqStimulusSource`, `ZmqSpikeSink`, and `SinkSendStats` only with `corpus-ipc` ([src/backend.rs:55-109](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/backend.rs#L55-L109)) |
| [`ingress`](2.3-Bounded-Ingress-Subsystem) | `BoundedIngress`, `MessageClass`, `OverflowPolicy`, `first_non_finite` | Four bounded class queues, overflow policies, metrics, typed `corpus-ipc` validation, the shared non-finite check ([src/ingress/mod.rs:41-101](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/ingress/mod.rs#L41-L101)) |
| [`checkpoint`](2.4-Checkpoint-Loading-and-Model-Provenance) | `restore_network`, `ModelProvenance` | Distill sidecar restore and validation (live) or a blank network (simulation) |
| [`health`](2.5-Health-State-Machine) | `HealthMachine`, `HealthHandle`, `HealthSnapshot` | Liveness, readiness, degradation, sticky fatal |
| [`control`](2.6-Control-Surface-and-Metrics-Endpoints) | `serve`, `serve_listener` | Optional `/livez`, `/readyz`, `/health`, `/metrics` listener on `control_bind` |
| [`registry`](2.7-Service-Registry) | `ServiceRegistry`, `ServiceConfig` | Config-driven named services |
| [`logging`](2.8-Logging-and-Tick-Diagnostics) *(new in #64)* | `validate_log_level`, `resolve_filter` | TOML `log_level` vocabulary and `RUST_LOG` precedence |
| [`runtime`](4.1-Deterministic-Runtime-Harness) | harness, fakes, fault injection | Deterministic fake-clock fault-injection harness for tests |

The module list is in [src/lib.rs:6-15](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/lib.rs#L6-L15). The crate-root re-exports are on [1.3](1.3-Library-API-Surface-srclibrs).

## One tick, end to end

Every tick runs `run_tick` ([src/daemon.rs:855-1043](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/daemon.rs#L855-L1043)). It has two fail-closed finite gates. The first sees only the packet from `StimulusSource::next_ingress`. The second sees the merged packet drained from the queues, which is the only place where packets from direct `BoundedIngress::enqueue` / `try_enqueue` show up.

```mermaid
flowchart TD
    SRC["StimulusSource::next_ingress()"] -->|"Err"| RERR["receive_errors += 1, rejected_batches += 1, rate-limited warn"]
    SRC -->|"Ok(None)"| ADMIT
    SRC -->|"Ok(Some(packet))"| G1{"Gate 1: packet not already rejected and first_non_finite finds NaN/Inf?"}
    G1 -->|"yes"| DROP1["record_non_finite_rejection: rejected_batches += 1; packet dropped"]
    G1 -->|"no"| OBS["IngressObserved if the packet carries finite input"]
    OBS --> ACC["account_and_admit_backend_packet"]
    ACC --> ADMIT["ingress.drain_for_tick(): all control, one reward, one sensory, all telemetry"]
    DROP1 --> ADMIT
    RERR --> ADMIT
    ADMIT --> MERGE["DrainedTick::into_packet() + apply_queue_pressure"]
    MERGE --> G2{"Gate 2: first_non_finite on the merged packet?"}
    G2 -->|"yes"| SKIP["record_non_finite_rejection; TickSucceeded; no step, no emit"]
    G2 -->|"no"| DEC["decode_inputs: copy stimuli, zero-fill, apply valid_mask, map 4 modulators"]
    DEC --> STEP["SpikingNetwork::step(stimuli, modulators)"]
    STEP -->|"Err"| FATAL1["HealthEvent::Fatal"]
    STEP -->|"Ok(spike ids)"| CONV["ticks += 1; ids to u16 SpikeEvent; out-of-range ids counted as dropped_spikes"]
    CONV --> EMIT["SpikeSink::emit(spikes, batch_time)"]
    EMIT -->|"Err"| FATAL2["emit_errors += 1; HealthEvent::Fatal"]
    EMIT -->|"Ok"| OK["HealthEvent::TickSucceeded"]
```

Things worth knowing:

- A receive error or a dropped non-finite backend packet does **not** skip the tick. The loop still drains whatever is already queued. `decode_inputs` then zero-fills the channels that vector does not cover ([src/daemon.rs:893-909](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/daemon.rs#L893-L909), [src/daemon.rs:1064-1095](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/daemon.rs#L1064-L1095)).
- A non-finite value that reaches gate 2 skips `network.step` and spike emission for that tick. It applies `TickSucceeded` and does not increment `stats.ticks` ([src/daemon.rs:927-945](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/daemon.rs#L927-L945)).
- A `step` error or a sink `emit` error applies `HealthEvent::Fatal { code: FatalCode::Unspecified, .. }`. The loop itself keeps running until a shutdown signal ([src/daemon.rs:953-963](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/daemon.rs#L953-L963), [src/daemon.rs:1020-1041](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/daemon.rs#L1020-L1041)).
- When every spike ID was out of `u16` range, nothing is published for that tick ([src/daemon.rs:1008-1013](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/daemon.rs#L1008-L1013)). Otherwise a batch is emitted every tick, including empty ones. With `corpus-ipc`, the sink may then suppress empty batches when `spine_pub_send_empty_batches = false` ([3.4](3.4-PUB-Egress-Lifecycle-Bind-Defaults-and-Loss-Semantics)).

## Process lifecycle

```mermaid
sequenceDiagram
    participant Bin as "brainstem-daemon (bin)"
    participant Cfg as "config::DaemonConfig"
    participant Log as "logging::resolve_filter"
    participant Ckpt as "checkpoint::restore_network"
    participant D as "BrainstemDaemon"
    participant RL as "run_loop"
    Bin->>Cfg: "DaemonConfig::load(path): parse, validate log_level and PUB opts"
    Bin->>Bin: "corpus-ipc only: set CORPUS_IPC_ZMQ_READOUT_IPC and SPIKENAUT_ZMQ_READOUT_IPC"
    Bin->>Log: "resolve_filter(log_level, RUST_LOG)"
    Bin->>Ckpt: "restore_network(cfg) before any socket"
    Bin->>Bin: "build BackendPair (ZMQ PUB: SNDHWM, LINGER, bind) or stub"
    Bin->>D: "try_with_backend(cfg, pair)"
    Bin->>D: "run_with_restored_network(network, provenance)"
    D->>RL: "start_control, boot_network (config validated in the constructor)"
    RL->>RL: "select: ticker, 60 s heartbeat, SIGINT/SIGTERM"
    RL->>RL: "on signal: BeginDrain, ingress.shutdown, stop_control, flush sink, shutdown source"
```

Details: [3.1 Entry Point](3.1-Entry-Point-and-Initialization-Sequence) and [2.1 Tick Loop](2.1-BrainstemDaemon-and-the-Tick-Loop).

## Where configuration lands

| Config | Consumed by |
|---|---|
| every key | `DaemonConfig::validate()`, called by `load`, the constructors, and `restore_network` ([3.2](3.2-Configuration-Reference-DaemonConfig#validation)) |
| `tick_rate_hz`, `channels` | `run_loop` interval and stimulus buffer ([src/daemon.rs:176-210](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/daemon.rs#L176-L210)) |
| `lif_count`, `izh_count`, `channels`, `runtime_mode`, `model_path` | `checkpoint::restore_network`, `validate_restored_pair` |
| `ingress` | `BoundedIngress::new` in `try_with_backend` |
| `services` | `ServiceRegistry::from_configs` in `try_with_backend` |
| `control_bind` | `start_control` in `run_loop` |
| `log_level` | `validate()`, binary `resolve_filter` |
| `spine_sub_port`, `spine_pub_*` | Binary only, with `corpus-ipc` ([src/bin/brainstem_daemon.rs:47-127](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs#L47-L127)) |

## Child pages

- [2.1 BrainstemDaemon and the Tick Loop](2.1-BrainstemDaemon-and-the-Tick-Loop)
- [2.2 Backend Abstraction Layer](2.2-Backend-Abstraction-Layer)
- [2.3 Bounded Ingress Subsystem](2.3-Bounded-Ingress-Subsystem) ([2.3.1](2.3.1-Message-Classes-Queues-and-Overflow-Policies), [2.3.2](2.3.2-corpus-ipc-Ingress-Validation), [2.3.3](2.3.3-Non-Finite-Ingress-Rejection))
- [2.4 Checkpoint Loading and Model Provenance](2.4-Checkpoint-Loading-and-Model-Provenance)
- [2.5 Health State Machine](2.5-Health-State-Machine)
- [2.6 Control Surface and Metrics Endpoints](2.6-Control-Surface-and-Metrics-Endpoints)
- [2.7 Service Registry](2.7-Service-Registry)
- [2.8 Logging and Tick Diagnostics](2.8-Logging-and-Tick-Diagnostics)
