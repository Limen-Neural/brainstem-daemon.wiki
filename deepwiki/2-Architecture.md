<!-- DeepWiki source=Limen-Neural/brainstem-daemon branch=main locale=en commit=45beb527 generated_at=2026-09-19T01:06:30.486181 -->

# Architecture

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [src/daemon.rs](src/daemon.rs)
- [src/lib.rs](src/lib.rs)

</details>



The `brainstem-daemon` is structured as a headless runtime for spiking neural networks, designed to bridge high-level service definitions with low-level neural simulation. The architecture is decoupled into primary domains: **I/O Abstraction**, **Bounded Ingress**, **Checkpoint Provenance**, **Health & Control**, and **Service Management**.

### Core System Components

The system is organized into modular subsystems that isolate concerns between data transport, checkpoint restoration, health management, and simulation logic:

| Module | Code Entity | Responsibility |
|:---|:---|:---|
| **Daemon** | `BrainstemDaemon` | Orchestrates the fixed-frequency tick loop, signal handling, and runtime configuration [src/daemon.rs:115-124](). |
| **Backend** | `BackendPair` | Provides pluggable traits for stimulus ingress and spike egress [src/backend.rs:76-79](). |
| **Ingress** | `BoundedIngress` | Manages class-isolated bounded queues feeding the 1 kHz loop [src/lib.rs:26-29](). |
| **Checkpoint** | `restore_network` | Restores and validates Distill sidecar `snn_model.json` models [src/checkpoint:1-5](). |
| **Health** | `HealthMachine` | Tracks system phases, fatal error codes, and health snapshots [src/health:1-5](). |
| **Control** | `src/control.rs` | Serves process HTTP telemetry endpoints (`/livez`, `/readyz`, `/health`, `/metrics`) [src/lib.rs:8-8](). |
| **Registry** | `ServiceRegistry` | Manages service definitions and lifecycle states [src/registry.rs:35-38](). |

For a deep dive into the orchestration logic, see [BrainstemDaemon and the Tick Loop](#2.1).

### Data Flow and Abstraction

The daemon operates on a strict "Tick" boundary. In each tick, data flows from a `StimulusSource` through the `SpikingNetwork` and out to a `SpikeSink`. This flow is mediated by the `BackendPair` abstraction [src/backend.rs:76-79](), which allows the daemon to remain agnostic of the underlying transport (e.g., ZeroMQ vs. In-memory stubs).

#### From Natural Language to Code: The Tick Pipeline
The following diagram maps the logical data flow to the specific code entities responsible for each stage, bridging natural language spaces to code entities.

**Diagram: Logical Data Flow to Code Entity Mapping**
```mermaid
graph TD
    subgraph "IngressSpace"
        A["ExternalStimuli"] --> B["StimulusSource::next_ingress()"]
        B --> C["IngressPacket"]
    end

    subgraph "ProcessingSpace[src/daemon.rs]"
        C --> D["decode_inputs()"]
        D --> E["SpikingNetwork::step()"]
        E --> F["SpikeEventVector"]
    end

    subgraph "EgressSpace"
        F --> G["SpikeSink::emit()"]
        G --> H["DownstreamConsumers"]
    end

    [src/backend.rs:40-42] --> B
    [src/backend.rs:20-26] --> C
    [src/daemon.rs:209-211] --> D
    [src/daemon.rs:152-158] --> E
    [src/backend.rs:58-65] --> G
```
**Sources:** [src/backend.rs:20-79](), [src/daemon.rs:149-165](), [src/daemon.rs:209-245]()

---

### 2.1. BrainstemDaemon and the Tick Loop
The core orchestrator is defined in `src/daemon.rs`, handling configuration loading via `DaemonConfig::load`, runtime mode selection (`RuntimeMode::Live` vs `RuntimeMode::Simulation`), and the fixed-rate Tokio tick loop (`run_tick`) [src/daemon.rs:51-78](). It coordinates ingress draining, input decoding, network stepping, and spike emission while observing `RuntimeStats` [src/daemon.rs:105-113](). 

For details, see [BrainstemDaemon and the Tick Loop](#2.1).

**Sources:** [src/daemon.rs:51-113]()

---

### 2.2. Backend Abstraction Layer
The `BackendPair` structure in `src/backend.rs` couples `StimulusSource` and `SpikeSink` trait implementations [src/backend.rs:40-79](). It provides stub implementations (`StubStimulusSource`, `NoopSpikeSink`, `CollectingSpikeSink`) as well as feature-gated ZMQ transport backends [src/lib.rs:16-19]().

For details, see [Backend Abstraction Layer](#2.2).

**Sources:** [src/backend.rs:40-79](), [src/lib.rs:16-19]()

---

### 2.3. Bounded Ingress Subsystem
The `src/ingress` module implements class-isolated bounded queues (`BoundedIngress`, `MessageClass`) that feed the 1 kHz loop [src/lib.rs:26-29](). It enforces overflow policies and processes `corpus-ipc` payloads under rigorous validation limits (`MAX_PAYLOAD_LEN`, `MAX_QUEUE_CAPACITY`) [src/lib.rs:26-29]().

For details, see [Bounded Ingress Subsystem](#2.3).

**Sources:** [src/lib.rs:26-29]()

---

### 2.4. Checkpoint Loading and Model Provenance
The `src/checkpoint` module implements Distill sidecar `snn_model.json` restoration via `restore_network` [src/checkpoint:1-5](), establishing `ModelProvenance` through `sha2` hashing, schema validation, and strict dimension/finiteness checks. Live mode enforces a fail-closed gate rejecting blank networks or legacy FPGA `.mem` dumps.

For details, see [Checkpoint Loading and Model Provenance](#2.4).

**Sources:** [src/checkpoint:1-5](), [src/lib.rs:20-20]()

---

### 2.5. Health State Machine
The `src/health` module maintains system operational phases via `HealthMachine`, `HealthHandle`, and `HealthSnapshot` [src/lib.rs:22-25](). It evaluates reason and fatal error codes across system or fake clock contexts to enforce the health contract specified in `docs/health.md`.

For details, see [Health State Machine](#2.5).

**Sources:** [src/lib.rs:22-25]()

---

### 2.6. Control Surface and Metrics Endpoints
The `src/control.rs` module exposes an optional HTTP control listener bound via `control_bind` in `DaemonConfig` [src/daemon.rs:77-77](). It serves status endpoints (`/livez`, `/readyz`, `/health`, `/metrics`), translating internal `HealthSnapshot` and ingress metrics into observable runtime signals [src/lib.rs:8-8]().

For details, see [Control Surface and Metrics Endpoints](#2.6).

**Sources:** [src/lib.rs:8-8](), [src/daemon.rs:77-77]()

---

### 2.7. Service Registry
The `ServiceRegistry` in `src/registry.rs` maps `ServiceConfig` definitions into a searchable `HashMap` using last-writer-wins resolution during initialization [src/registry.rs:35-38](). Services can be dynamically revoked via `enabled: false` serde helpers integrated directly into `DaemonConfig.services` [src/daemon.rs:65-65]().

**Diagram: Service Configuration to Registry Mapping**
```mermaid
graph LR
    subgraph "ConfigSpace[TOML]"
        CFG["DaemonConfig.services"]
    end

    subgraph "RegistrySpace[src/registry.rs]"
        SR["ServiceRegistry"]
        HM["HashMap<String,ServiceConfig>"]
    end

    CFG -- "ServiceRegistry::from_configs()" --> SR
    SR -- "owns" --> HM

    [src/daemon.rs:65-65] --> CFG
    [src/registry.rs:35-38] --> SR
```
**Sources:** [src/daemon.rs:65-65](), [src/registry.rs:35-38]()

For details, see [Service Registry](#2.7).
