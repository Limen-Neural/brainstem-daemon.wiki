
# Glossary

*Checked against `main` @ `dff30b0` (0.3.0).*

<details>
<summary>Relevant source files</summary>


- [CHANGELOG.md](https://github.com/Limen-Neural/brainstem-daemon/blob/main/CHANGELOG.md)
- [README.md](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md)
- [src/health/mod.rs](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/health/mod.rs)
- [src/ingress/corpus.rs](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/ingress/corpus.rs)
- [src/ingress/mod.rs](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/ingress/mod.rs)
- [src/ingress/tests.rs](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/ingress/tests.rs)
- [src/lib.rs](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/lib.rs)

</details>



## Purpose and Scope

This glossary defines the technical terminology, biological metaphors, domain-specific concepts, and abbreviations used across the `brainstem-daemon` codebase. It maps abstract spiking neural network (SNN) concepts, architectural boundaries, and configuration parameters to specific Rust code entities, structs, traits, and modules.

Sources:
* [README.md:1-137](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L1-L137)
* [CHANGELOG.md:1-109](https://github.com/Limen-Neural/brainstem-daemon/blob/main/CHANGELOG.md?plain=1#L1-L109)
* [src/lib.rs:1-31](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/lib.rs#L1-L31)

---

## Biological Metaphors & Core System Concepts

### Soma & brainstem-daemon
In biology, the soma is the compact cell body of a neuron. In the Spikenaut stack, `brainstem-daemon` (historically referenced as `soma-daemon`) is the canonical headless Rust binary that houses the neural engine and executes the primary `SpikingNetwork` tick loop [README.md:28-35](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L28-L35).

### Spine & Spine Ports
The spine represents the central nervous system communication highway. In code configuration, spine ports refer to the ZeroMQ PUB/SUB sockets used for high-frequency stimulus ingress and spike egress [README.md:22-24](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L22-L24).
* **Spine Sub Port**: The TCP port the daemon's SUB socket **connects** to (`tcp://127.0.0.1:<port>`, via `CORPUS_IPC_ZMQ_READOUT_IPC`) for incoming stimulus batches [README.md:155-165](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L155-L165).
* **Spine Pub Port**: The TCP port where the daemon **binds** its ZMQ PUB socket for spike events. Since #74 the bind host is `spine_pub_bind_host`, which defaults to `127.0.0.1` [README.md:155-165](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L155-L165).

### Neuromodulators
Chemical regulating signals (such as dopamine, serotonin, acetylcholine, and norepinephrine) that modulate synaptic plasticity and neural excitability within the `neuromod::SpikingNetwork` [CHANGELOG.md:119-124](https://github.com/Limen-Neural/brainstem-daemon/blob/main/CHANGELOG.md?plain=1#L119-L124). Decoded from incoming IPC payloads and passed into each tick [src/ingress/corpus.rs:100-130](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/ingress/corpus.rs#L100-L130).

### Tick / Tick Loop
The fundamental unit of time execution within the daemon. Driven by a fixed-rate `tokio::time::interval`, each tick executes `run_tick`, processing queued ingress packets, stepping the SNN engine, and emitting spike events [README.md:20-24](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L20-L24).

Sources:
* [README.md:11-55](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L11-L55)
* [CHANGELOG.md:99-108](https://github.com/Limen-Neural/brainstem-daemon/blob/main/CHANGELOG.md?plain=1#L99-L108)
* [src/ingress/corpus.rs:100-130](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/ingress/corpus.rs#L100-L130)

---

## Architecture & Runtime Entities

### BackendPair
A container struct holding a boxed `StimulusSource` and a boxed `SpikeSink`, serving as the primary dependency injection abstraction to switch between stub implementations and ZeroMQ IPC backends [CHANGELOG.md:64-67](https://github.com/Limen-Neural/brainstem-daemon/blob/main/CHANGELOG.md?plain=1#L64-L67).

### BoundedIngress
A sub-system managing class-isolated, bounded FIFO queues that feed the 1 kHz tick loop, preventing bulk telemetry or spike floods from starving control or reward signals [CHANGELOG.md:82-89](https://github.com/Limen-Neural/brainstem-daemon/blob/main/CHANGELOG.md?plain=1#L82-L89).

### MessageClass
An enumeration of ingress message priorities: `Sensory`, `Reward`, `Control`, and `Telemetry`, establishing drain-priority ordering during network execution [src/ingress/mod.rs:113-142](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/ingress/mod.rs#L113-L142).

### OverflowPolicy
Defines the strategy adopted when an ingress queue hits its configured capacity limit: `BlockTimeout`, `Reject`, `DropOldest`, or `Coalesce` [src/ingress/mod.rs:145-167](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/ingress/mod.rs#L145-L167).

### HealthMachine
The process health tracking component managing liveness, readiness, recoverable degradation, and sticky fatal error states, exposed via library handles and control endpoints [CHANGELOG.md:31-35](https://github.com/Limen-Neural/brainstem-daemon/blob/main/CHANGELOG.md?plain=1#L31-L35), [src/health/mod.rs:1-25](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/health/mod.rs#L1-L25).

### ModelProvenance
Metadata tracking information (file path, SHA-256 hash, schema ID, encoder lineage) associated with a restored Distill sidecar model checkpoint [CHANGELOG.md:41-46](https://github.com/Limen-Neural/brainstem-daemon/blob/main/CHANGELOG.md?plain=1#L41-L46).

### ServiceRegistry
A configuration-driven registry managing named logical services with last-writer-wins semantics and dynamic revocation via an `enabled: false` flag [CHANGELOG.md:61-63](https://github.com/Limen-Neural/brainstem-daemon/blob/main/CHANGELOG.md?plain=1#L61-L63).

Sources:
* [CHANGELOG.md:31-89](https://github.com/Limen-Neural/brainstem-daemon/blob/main/CHANGELOG.md?plain=1#L31-L89)
* [src/lib.rs:18-31](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/lib.rs#L18-L31)
* [src/ingress/mod.rs:113-167](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/ingress/mod.rs#L113-L167)
* [src/health/mod.rs:1-25](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/health/mod.rs#L1-L25)

---

## 0.3.0 Terms (added at `57a3af6`)

| Term | Meaning | Source |
|---|---|---|
| `OccurrenceLimiter` | Private limiter for repeated tick diagnostics. One instance each covers receive errors, emit errors, dropped spike ids, and non-finite rejections. The first occurrence of a key always logs. After that, a line needs **both** the 1,000-occurrence interval **and** a 1 s gap since the previous line. A key change resets the counters. | [src/daemon.rs:688-737](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/daemon.rs#L688-L737) |
| `DIAGNOSTIC_INTERVAL` / `DIAGNOSTIC_MIN_GAP` | The limiter's constants, `1_000` occurrences and `Duration::from_secs(1)` | [src/daemon.rs:676-678](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/daemon.rs#L676-L678) |
| `NON_FINITE_DIAGNOSTIC_CATEGORY` | The fixed limiter key `"rejected non-finite ingress"`. It deliberately leaves out the vector index, so a source that alternates NaN positions cannot bypass the limiter | [src/daemon.rs:679-685](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/daemon.rs#L679-L685) |
| Heartbeat | An `info` line every 60 s with tick count and the `RuntimeStats` counters | [src/daemon.rs:216-253](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/daemon.rs#L216-L253) |
| `NonFiniteInput` / `first_non_finite` | The single non-finite choke point. It returns `Stimulus { index }` or `Modulator { index }` for the first NaN/±∞ in a packet. Display: `non-finite stimulus at index N` | [src/ingress/mod.rs:41-101](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/ingress/mod.rs#L41-L101) |
| `rejected_batches` | `RuntimeStats` counter. It is bumped on a backend receive error, on a packet the backend flagged `rejected`, and on each non-finite rejection at either gate. A finite `rejected` packet is still admitted | [src/daemon.rs:36-60](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/daemon.rs#L36-L60) |
| `SinkSendStats` | `ZmqSpikeSink` publisher-side counters: `attempted` (`send()` called, including failed calls), `suppressed` (empty batch withheld), `failed` (`send()` errored, a subset of `attempted`). Subscriber-side PUB loss is **not** measured | [src/backend.rs:366-379](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/backend.rs#L366-L379) |
| `spine_pub_bind_host` | PUB bind host. Default `127.0.0.1`; set `0.0.0.0` to expose the socket. Must be an IP literal, DNS hostname, or `*` | [src/config.rs:216-254](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/config.rs#L216-L254) |
| `DaemonConfig::validate()` | Single config gate used by `load`, the constructors, and `restore_network` (2026-10-16) | [src/config.rs:116-151](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/config.rs#L116-L151) |
| `MAX_NETWORK_INPUTS` | 1,048,576: cap on `(lif_count + izh_count) * channels` weight / per-input-state slots | [src/config.rs:15-17](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/config.rs#L15-L17) |
| `spine_pub_sndhwm` / `spine_pub_linger_ms` | Explicit finite ZMQ send high-water mark (default `1000`) and `LINGER` (default `0`). Both are validated at load | [src/config.rs:139-158](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/config.rs#L139-L158) |
| `spine_pub_send_empty_batches` | When `true` (default), a frame is sent every tick even with zero spikes | [src/backend.rs:443-497](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/backend.rs#L443-L497) |
| `pub_endpoint` | Builds `tcp://host:port` for the PUB bind and brackets IPv6 literals. Reachable as `brainstem_daemon::config::pub_endpoint` and `brainstem_daemon::daemon::pub_endpoint` | [src/config.rs:160-172](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/config.rs#L160-L172) |
| `TickFixture` | Test-only helper in `daemon.rs` tests that drives `run_tick` with a fake source and sink for the non-finite regressions | [src/daemon.rs:1629](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/daemon.rs#L1629) |
| Packaged-release qualification | The fourth CI job. It builds the `.crate`, extracts it, then builds, tests, documents, installs, and smoke-tests it in stub and `corpus-ipc` modes, and dry-runs `cargo publish` | [.github/scripts/qualify-package.py](https://github.com/Limen-Neural/brainstem-daemon/blob/main/.github/scripts/qualify-package.py) |
| `identity.json` | The first evidence file the qualifier writes: `{"sha", "package", "status"}`, with `status` starting as `"running"` | [.github/scripts/qualify-package.py:383-401](https://github.com/Limen-Neural/brainstem-daemon/blob/main/.github/scripts/qualify-package.py#L383-L401) |

---

## Domain Concepts & External Integrations

### corpus-ipc
An external crate defining typed wire schemas and serialization contracts (`IpcMessage`, `StimulusBatch`, etc.) used for inter-process communication across the Spikenaut stack [README.md:38-49](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L38-L49), [src/ingress/corpus.rs:1-12](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/ingress/corpus.rs#L1-L12).

### thalamic-relay
A separate process responsible for sensory collection, NVML/GPU telemetry, and deterministic hardware safety thresholds, completely decoupled from `brainstem-daemon`'s SNN execution loop [README.md:28-57](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L28-L57).

### runtime_mode
Configuration parameter distinguishing between live execution mode (which requires a valid Distill sidecar checkpoint before startup) and explicit `simulation` mode (permitting blank networks via `with_dimensions()`) [CHANGELOG.md:41-48](https://github.com/Limen-Neural/brainstem-daemon/blob/main/CHANGELOG.md?plain=1#L41-L48).

### valid_mask
A boolean mask vector accompanying stimulus batches in `corpus-ipc` payloads, preserved through ingress validation to indicate valid versus masked sensor channels [src/ingress/corpus.rs:186-190](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/ingress/corpus.rs#L186-L190).

### Distill sidecar (`snn_model.json`)
The exported spiking neural network checkpoint file loaded and validated by `restore_network` prior to entering the tick loop [CHANGELOG.md:41-46](https://github.com/Limen-Neural/brainstem-daemon/blob/main/CHANGELOG.md?plain=1#L41-L46). The Hugging Face `rmems/Spikenaut-SNN` sidecar is the intended source but currently fails closed because it carries `output_weights`; the supported live checkpoint is the committed synthetic fixture `tests/fixtures/live/snn_model.json` (#105).

Sources:
* [README.md:28-57](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L28-L57)
* [CHANGELOG.md:41-48](https://github.com/Limen-Neural/brainstem-daemon/blob/main/CHANGELOG.md?plain=1#L41-L48)
* [src/ingress/corpus.rs:1-12](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/ingress/corpus.rs#L1-L12)

---

## Domain Abbreviations

| Abbreviation | Full Term | Context |
| :--- | :--- | :--- |
| **SNN** | Spiking Neural Network | The core computational model executed by the daemon [README.md:11-14](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L11-L14) |
| **LIF** | Leaky Integrate-and-Fire | A computationally efficient point neuron model supported by `neuromod` [README.md:20-22](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L20-L22) |
| **IZH** | Izhikevich | A biologically plausible, computationally efficient neuron model [CHANGELOG.md:99-104](https://github.com/Limen-Neural/brainstem-daemon/blob/main/CHANGELOG.md?plain=1#L99-L104) |
| **R-STDP** | Reward-Modulated Spike-Timing-Dependent Plasticity | Synaptic learning rule configured in loaded engine checkpoints [CHANGELOG.md:99-104](https://github.com/Limen-Neural/brainstem-daemon/blob/main/CHANGELOG.md?plain=1#L99-L104) |
| **IPC** | Inter-Process Communication | Wire-level message exchange mechanism between daemons [README.md:38-49](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L38-L49) |
| **PUB/SUB** | Publish / Subscribe | ZeroMQ communication pattern for spine messaging [README.md:22-24](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L22-L24) |
| **MSRV** | Minimum Supported Rust Version | Pinned strictly to Rust 1.99.0 across the workspace [README.md:100-106](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L100-L106) |

Sources:
* [README.md:11-101](https://github.com/Limen-Neural/brainstem-daemon/blob/main/README.md?plain=1#L11-L101)
* [CHANGELOG.md:99-104](https://github.com/Limen-Neural/brainstem-daemon/blob/main/CHANGELOG.md?plain=1#L99-L104)

---

## Natural Language to Code Mapping

### Data Flow Entities

This diagram bridges natural language data flow concepts to concrete code traits and structures in `src/backend.rs` and `src/daemon.rs`.

```mermaid
graph TD
    subgraph NL1["Natural Language Space"]
        A["External Stimuli"]
        B["SNN Engine"]
        C["Spike Egress"]
    end

    subgraph BK1["Code Entity Space: src/backend.rs (ingress side)"]
        D["StimulusSource (trait)"]
        E["IngressPacket (struct)"]
    end

    subgraph DM["Code Entity Space: src/daemon.rs + src/ingress"]
        Q["BoundedIngress::admit_backend_packet / drain_for_tick"]
        NF["first_non_finite gate (NonFiniteInput)"]
        F["run_tick (function)"]
        G["neuromod::SpikingNetwork::step"]
        H["SpikeEvent (struct)"]
    end

    subgraph BK2["Code Entity Space: src/backend.rs (egress side)"]
        I["SpikeSink (trait)"]
        J["ZmqSpikeSink (struct, corpus-ipc)"]
    end

    A -->|"yields"| D
    D -->|"next_ingress"| E
    E -->|"admitted into"| Q
    Q -->|"drained by"| F
    F -->|"checks"| NF
    NF -->|"finite"| G
    B -.->|"is"| G
    G -->|"spikes"| H
    H -->|"emit"| I
    J -->|"implements"| I
    I -.->|"is"| C
```

### Subsystem Architecture Mapping

This diagram maps architectural subsystems and configuration concepts to their implementation structs and modules.

```mermaid
graph LR
    subgraph NL2["Natural Language Space"]
        K["Bounded Ingress Queues"]
        L["Health Management"]
        M["Model Provenance"]
        N["Service Registry"]
    end

    subgraph CE["Code Entity Space"]
        O["BoundedIngress (src/ingress/mod.rs)"]
        P["HealthMachine (src/health/mod.rs)"]
        Q2["ModelProvenance (src/checkpoint/)"]
        R["ServiceRegistry (src/registry.rs)"]
    end

    K --- O
    L --- P
    M --- Q2
    N --- R
    O -->|"feeds"| S["BrainstemDaemon (src/daemon.rs)"]
    S -->|"applies events to"| P
    Q2 -->|"validated by validate_restored_pair"| S
    S -->|"holds, exposes registry()"| R
```

Sources:
* [src/lib.rs:18-31](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/lib.rs#L18-L31)
* [src/backend.rs:1-80](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/backend.rs#L1-L80)
* [src/daemon.rs:41-168](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/daemon.rs#L41-L168)
* [src/ingress/mod.rs:1-272](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/ingress/mod.rs#L1-L272)
* [src/health/mod.rs:1-25](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/health/mod.rs#L1-L25)
