<!-- DeepWiki source=Limen-Neural/brainstem-daemon branch=main locale=en commit=45beb527 generated_at=2026-09-19T01:06:30.486181 -->

# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [README.md](README.md)
- [src/lib.rs](src/lib.rs)

</details>



The `brainstem-daemon` is a headless, inference-only spiking neural-network (SNN) runtime written in Rust [README.md:11-14](). It serves as the canonical execution engine for the Limen-Neural stack, driving the simulation of biological neuron models (such as LIF and Izhikevich) in a real-time, fixed-frequency loop [README.md:20-23](). 

The daemon is designed with strict modularity, separating its core SNN logic from networking and hardware safety concerns through a pluggable backend system and independent process boundaries [README.md:28-35]().

Sources: [README.md:11-35]()

## Role in the Limen-Neural Stack

`brainstem-daemon` operates alongside `thalamic-relay` and `corpus-ipc` as distinct failure domains [README.md:28-31](). While `thalamic-relay` manages sensory collection and hardware safety (thermal/power thresholds, NVML/GPU telemetry), and `corpus-ipc` defines the published wire schemas, `brainstem-daemon` owns exclusively the software `SpikingNetwork` tick loop and inference execution [README.md:30-49]().

**System Integration Diagram**
```mermaid
graph TD
    subgraph "LimenNeuralStack"
        TR["thalamic-relay"] -- "Sensory/Safety" --> CI["corpus-ipc"]
        CI -- "IngressPacket" --> BD["BrainstemDaemon"]
        BD -- "SpikeEvent" --> SB["silicon-bridge"]
    end

    subgraph "CodeEntitySpace"
        BD --> SN["neuromod::SpikingNetwork"]
        BD --> SR["ServiceRegistry"]
        BD --> BP["BackendPair"]
        BD --> DG["src/daemon.rs"]
    end

    direction LR
```
Sources: [README.md:28-55](), [src/lib.rs:6-13]()

## Key Design Constraints

The runtime operates under several strict constraints:
* **Inference-Only**: Weight optimization and training reside entirely within the separate `plasticity-lab` project [README.md:13-14]().
* **Fail-Closed Philosophy**: Startup requires valid model provenance; missing, corrupt, or non-finite checkpoints fail closed [AGENTS.md:95-97]().
* **Process Isolation**: Hardware safety is maintained by `thalamic-relay` even if `brainstem-daemon` restarts or is unavailable [README.md:57]().

For detailed discussions on these principles, see [Project Purpose and Design Constraints](#1.1).

Sources: [README.md:13-14](), [README.md:57](), [AGENTS.md:95-97]()

## Core Architecture and Library API

The crate is structured around modular subsystems handling checkpointer state, control surfaces, health tracking, bounded ingress, and runtime execution [src/lib.rs:6-13](). 

**Runtime Execution and Code Mapping**
```mermaid
graph TD
    subgraph "CodeEntitySpace"
        CLI["src/bin/brainstem_daemon.rs"] --> DC["DaemonConfig"]
        DC --> BD["BrainstemDaemon"]
        BD --> TK["src/daemon.rs:run_tick"]
        TK --> BI["src/ingress::BoundedIngress"]
        TK --> BK["src/backend.rs:BackendPair"]
        TK --> HM["src/health::HealthMachine"]
    end

    direction LR
```
Sources: [src/lib.rs:6-29](), [src/bin/brainstem_daemon.rs:1-25]()

## Child Pages

For more in-depth exploration of the `brainstem-daemon` codebase, consult the following child pages:

- **[Project Purpose and Design Constraints](#1.1)** — Detailed analysis of the inference-only mandate, fail-closed design, biological metaphors, and strict separation of concerns from hardware safety layers.
- **[Changelog and Version History](#1.2)** — Version-by-version evolution, including the rename from `soma-daemon`, MSRV pinning to Rust 1.98.1, pluggable backends, and health state machine hardening.
- **[Library API Surface (src/lib.rs)](#1.3)** — Complete module map of the crate and public re-exports available to downstream integrators.

Sources: [README.md:1-101](), [src/lib.rs:1-29]()
