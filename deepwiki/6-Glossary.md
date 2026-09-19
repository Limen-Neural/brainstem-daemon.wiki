<!-- DeepWiki source=Limen-Neural/brainstem-daemon branch=main locale=en commit=45beb527 generated_at=2026-09-19T01:06:30.486181 -->

# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](CHANGELOG.md)
- [README.md](README.md)
- [src/health/mod.rs](src/health/mod.rs)
- [src/ingress/corpus.rs](src/ingress/corpus.rs)
- [src/ingress/mod.rs](src/ingress/mod.rs)
- [src/ingress/tests.rs](src/ingress/tests.rs)
- [src/lib.rs](src/lib.rs)

</details>



## Purpose and Scope

This glossary defines the technical terminology, biological metaphors, domain-specific concepts, and abbreviations used across the `brainstem-daemon` codebase. It maps abstract spiking neural network (SNN) concepts, architectural boundaries, and configuration parameters to specific Rust code entities, structs, traits, and modules.

Sources:
* [README.md:1-137]()
* [CHANGELOG.md:1-109]()
* [src/lib.rs:1-29]()

---

## Biological Metaphors & Core System Concepts

### Soma & brainstem-daemon
In biology, the soma is the compact cell body of a neuron. In the Spikenaut stack, `brainstem-daemon` (historically referenced as `soma-daemon`) is the canonical headless Rust binary that houses the neural engine and executes the primary `SpikingNetwork` tick loop [README.md:28-35]().

### Spine & Spine Ports
The spine represents the central nervous system communication highway. In code configuration, spine ports refer to the ZeroMQ PUB/SUB sockets used for high-frequency stimulus ingress and spike egress [README.md:22-25]().
* **Spine Sub Port**: The TCP port where the daemon subscribes to incoming stimulus batches [README.md:130-140]().
* **Spine Pub Port**: The TCP port where the daemon publishes generated spike events and readouts [README.md:130-140]().

### Neuromodulators
Chemical regulating signals (such as dopamine, serotonin, acetylcholine, and norepinephrine) that modulate synaptic plasticity and neural excitability within the `neuromod::SpikingNetwork` [CHANGELOG.md:99-104](). Decoded from incoming IPC payloads and passed into each tick [src/ingress/corpus.rs:107-118]().

### Tick / Tick Loop
The fundamental unit of time execution within the daemon. Driven by a fixed-rate `tokio::time::interval`, each tick executes `run_tick`, processing queued ingress packets, stepping the SNN engine, and emitting spike events [README.md:20-25]().

Sources:
* [README.md:11-55]()
* [CHANGELOG.md:99-108]()
* [src/ingress/corpus.rs:107-118]()

---

## Architecture & Runtime Entities

### BackendPair
A container struct holding a boxed `StimulusSource` and a boxed `SpikeSink`, serving as the primary dependency injection abstraction to switch between stub implementations and ZeroMQ IPC backends [CHANGELOG.md:64-67]().

### BoundedIngress
A sub-system managing class-isolated, bounded FIFO queues that feed the 1 kHz tick loop, preventing bulk telemetry or spike floods from starving control or reward signals [CHANGELOG.md:82-89]().

### MessageClass
An enumeration of ingress message priorities: `Sensory`, `Reward`, `Control`, and `Telemetry`, establishing drain-priority ordering during network execution [src/ingress/mod.rs:51-80]().

### OverflowPolicy
Defines the strategy adopted when an ingress queue hits its configured capacity limit: `BlockTimeout`, `Reject`, `DropOldest`, or `Coalesce` [src/ingress/mod.rs:83-105]().

### HealthMachine
The process health tracking component managing liveness, readiness, recoverable degradation, and sticky fatal error states, exposed via library handles and control endpoints [CHANGELOG.md:31-35](), [src/health/mod.rs:1-26]().

### ModelProvenance
Metadata tracking information (file path, SHA-256 hash, schema ID, encoder lineage) associated with a restored Distill sidecar model checkpoint [CHANGELOG.md:41-46]().

### ServiceRegistry
A configuration-driven registry managing named logical services with last-writer-wins semantics and dynamic revocation via an `enabled: false` flag [CHANGELOG.md:61-63]().

Sources:
* [CHANGELOG.md:31-89]()
* [src/lib.rs:16-29]()
* [src/ingress/mod.rs:51-105]()
* [src/health/mod.rs:1-26]()

---

## Domain Concepts & External Integrations

### corpus-ipc
An external crate defining typed wire schemas and serialization contracts (`IpcMessage`, `StimulusBatch`, etc.) used for inter-process communication across the Spikenaut stack [README.md:38-49](), [src/ingress/corpus.rs:1-13]().

### thalamic-relay
A separate process responsible for sensory collection, NVML/GPU telemetry, and deterministic hardware safety thresholds, completely decoupled from `brainstem-daemon`'s SNN execution loop [README.md:28-57]().

### runtime_mode
Configuration parameter distinguishing between live execution mode (which requires a valid Distill sidecar checkpoint before startup) and explicit `simulation` mode (permitting blank networks via `with_dimensions()`) [CHANGELOG.md:41-48]().

### valid_mask
A boolean mask vector accompanying stimulus batches in `corpus-ipc` payloads, preserved through ingress validation to indicate valid versus masked sensor channels [src/ingress/corpus.rs:186-190]().

### Distill sidecar (`snn_model.json`)
The exported spiking neural network checkpoint file (e.g., from Hugging Face `rmems/Spikenaut-SNN`) loaded and validated by `restore_network` prior to entering the tick loop [CHANGELOG.md:41-46]().

Sources:
* [README.md:28-57]()
* [CHANGELOG.md:41-48]()
* [src/ingress/corpus.rs:1-13]()

---

## Domain Abbreviations

| Abbreviation | Full Term | Context |
| :--- | :--- | :--- |
| **SNN** | Spiking Neural Network | The core computational model executed by the daemon [README.md:11-15]() |
| **LIF** | Leaky Integrate-and-Fire | A computationally efficient point neuron model supported by `neuromod` [README.md:20-22]() |
| **IZH** | Izhikevich | A biologically plausible, computationally efficient neuron model [CHANGELOG.md:99-104]() |
| **R-STDP** | Reward-Modulated Spike-Timing-Dependent Plasticity | Synaptic learning rule configured in loaded engine checkpoints [CHANGELOG.md:99-104]() |
| **IPC** | Inter-Process Communication | Wire-level message exchange mechanism between daemons [README.md:38-49]() |
| **PUB/SUB** | Publish / Subscribe | ZeroMQ communication pattern for spine messaging [README.md:22-25]() |
| **MSRV** | Minimum Supported Rust Version | Pinned strictly to Rust 1.98.1 across the workspace [README.md:98-101]() |

Sources:
* [README.md:11-101]()
* [CHANGELOG.md:99-104]()

---

## Natural Language to Code Mapping

### Data Flow Entities

This diagram bridges natural language data flow concepts to concrete code traits and structures in `src/backend.rs` and `src/daemon.rs`.

Title: "Natural Language Space to Code Entity Space: Data Flow"
```mermaid
graph TD
    subgraph "Natural Language Space"
        A["External Stimuli"]
        B["SNN Engine"]
        C["Spike Egress"]
    end

    subgraph "Code Entity Space [src/backend.rs]"
        A -->|yields| D["StimulusSource (Trait)"]
        D -->|wraps| E["IngressPacket (Struct)"]
    end

    subgraph "Code Entity Space [src/daemon.rs]"
        E -->|processed by| F["run_tick (Function)"]
        F -->|drives| G["neuromod::SpikingNetwork"]
        G -->|emits| H["SpikeEvent (Struct)"]
    end

    subgraph "Code Entity Space [src/backend.rs]"
        H -->|handled by| I["SpikeSink (Trait)"]
        I -->|publishes| J["ZmqSpikeSink (Struct)"]
    end

    Sources: [src/backend.rs:1-80](), [src/daemon.rs:100-220]()
```

### Subsystem Architecture Mapping

This diagram maps architectural subsystems and configuration concepts to their implementation structs and modules.

Title: "Natural Language Space to Code Entity Space: Subsystems"
```mermaid
graph LR
    subgraph "Natural Language Space"
        K["Bounded Ingress Queues"]
        L["Health Management"]
        M["Model Provenance"]
        N["Service Registry"]
    end

    subgraph "Code Entity Space"
        K --- O["BoundedIngress [src/ingress/mod.rs]"]
        L --- P["HealthMachine [src/health/mod.rs]"]
        M --- Q["ModelProvenance [src/checkpoint/]"]
        N --- R["ServiceRegistry [src/registry.rs]"]
    end

    O -->|feeds| S["BrainstemDaemon [src/daemon.rs]"]
    P -->|monitors| S
    Q -->|validates| S
    R -->|configures| S

    Sources: [src/lib.rs:16-29](), [src/ingress/mod.rs:1-210](), [src/health/mod.rs:1-26]()
```

Sources:
* [src/lib.rs:16-29]()
* [src/backend.rs:1-80]()
* [src/daemon.rs:100-220]()
* [src/ingress/mod.rs:1-210]()
* [src/health/mod.rs:1-26]()
