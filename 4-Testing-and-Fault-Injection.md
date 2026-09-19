<!-- DeepWiki source=Limen-Neural/brainstem-daemon branch=main locale=en commit=45beb527 generated_at=2026-09-19T01:06:30.486181 -->

# Testing and Fault Injection

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/runtime/mod.rs](src/runtime/mod.rs)
- [tests/fixtures/thalamic_producer.rs](tests/fixtures/thalamic_producer.rs)
- [tests/thalamic_brainstem_smoke.rs](tests/thalamic_brainstem_smoke.rs)

</details>



## Purpose and Scope

This page provides a high-level overview of the testing and fault-injection strategy employed in `brainstem-daemon`. The test architecture combines colocated module unit tests, a deterministic CPU-only runtime harness for fault injection and restart validation, and an end-to-end thalamic integration smoke test suite [tests/thalamic_brainstem_smoke.rs:4-7](), [src/runtime/mod.rs:4-9](). 

As a parent page, this document outlines the major testing subsystems. For deep technical details, specific implementations, and matrix behaviors, refer to the child pages linked below:
- Deterministic Runtime Harness: See [Deterministic Runtime Harness](#4.1)
- Thalamic Integration Smoke Test: See [Thalamic Integration Smoke Test](#4.2)
- Module Test Suites: See [Module Test Suites (health, ingress, checkpoint)](#4.3)

Sources: `tests/thalamic_brainstem_smoke.rs:4-7`, `src/runtime/mod.rs:4-9`

---

## 4.1. Deterministic Runtime Harness

The `src/runtime` module implements a deterministic, CPU-only fake-clock and fake-core harness (`RuntimeHarness`) designed to validate daemon restart semantics and fault recovery [src/runtime/mod.rs:4-12](). While the live `BrainstemDaemon` tick loop relies on wall-clock `tokio` time, the runtime harness pins initialization, checkpoint validation, ingress ingestion, tick execution, metric publishing, and shutdown behaviors against a seed matrix (`FAULT_SEEDS`) [src/runtime/mod.rs:4-9](), [src/runtime/mod.rs:95-95]().

The durable state mechanism (`DurableStore`) tracks session monotonicity and in-flight markers to ensure safe crash recovery [src/runtime/mod.rs:13-28](). Fault injection points (`FaultPoint`) wrap operational boundaries (`Boundary`) to simulate closed channels, malformed checkpoints, core step errors, backpressure timeouts, and interrupted shutdowns [src/runtime/mod.rs:44-92]().

For detailed coverage of fake clocks, fakes, durable state records, and fault injection matrices, see [Deterministic Runtime Harness](#4.1).

Sources: `src/runtime/mod.rs:4-12`, `src/runtime/mod.rs:44-92`, `src/runtime/mod.rs:95-95`

### Diagram: Runtime Harness & Fault Injection Architecture

```mermaid
graph TD
    subgraph "Code Entity Space"
        HB[HarnessBuilder] --> RH[RuntimeHarness]
        RH --> FC[FakeCore]
        RH --> DS[DurableStore]
        RH --> FC_Clock[FakeClock]
        FP[FaultPoint] --> RH
        BO[Boundary] --> FP
    end
```
Sources: `src/runtime/mod.rs:36-42`, `src/runtime/mod.rs:57-65`

---

## 4.2. Thalamic Integration Smoke Test

The integration smoke test suite (`tests/thalamic_brainstem_smoke.rs`) verifies end-to-end telemetry flow from a simulated thalamic producer (`ThalamicProducer`) through `corpus-ipc` framing into the brainstem runtime [tests/thalamic_brainstem_smoke.rs:4-23](). 

The test harness uses test doubles such as `QueuedStimulusSource` and `CaptureTransport` to inspect serialized frame transmission and mock packet delivery without requiring live ZeroMQ sockets [tests/thalamic_brainstem_smoke.rs:55-83](). Fixtures ensure that thermal and hardware-safety logic (`ThalamicProducer::safety_tick`) remain strictly decoupled from spiking network instances (`SpikingNetwork`) [tests/fixtures/thalamic_producer.rs:6-10]().

For detailed mechanics of test doubles, batch encoding, sidecar validation, and safety-isolation assertions across restarts, see [Thalamic Integration Smoke Test](#4.2).

Sources: `tests/thalamic_brainstem_smoke.rs:4-23`, `tests/fixtures/thalamic_producer.rs:6-10`

### Diagram: Thalamic Smoke Test Dataflow

```mermaid
graph TD
    subgraph "Code Entity Space"
        TP[ThalamicProducer] -->|encode_frame| SB[StimulusBatch]
        SB -->|publish| CT[CaptureTransport]
        CT -->|accept_ipc_json| IP[IngressPacket]
        IP -->|next_ingress| QSS[QueuedStimulusSource]
        QSS --> BD[BrainstemDaemon]
        BD --> CSS[CollectingSpikeSink]
    end
```
Sources: `tests/thalamic_brainstem_smoke.rs:55-83`, `tests/fixtures/thalamic_producer.rs:73-78`

---

## 4.3. Module Test Suites (Health, Ingress, Checkpoint)

Individual crates and internal modules maintain colocated test suites that assert core behavioral invariants before integration:
- **Health Subsystem:** Asserts state machine phase transitions, reason code mapping, and liveness contracts [src/health/tests.rs]() (see child page).
- **Ingress Subsystem:** Validates bounded queue overflow policies (`OverflowPolicy`), channel isolation, and `corpus-ipc` schema token checks (`STIMULUS_SCHEMA`) [src/ingress/corpus.rs:16-18]().
- **Checkpoint Subsystem:** Verifies Distill sidecar restore rules, sha2 hashing, finiteness checks, and live-mode fail-closed gates [src/checkpoint]().

For detailed code walkthroughs of per-module test suites, assertion macros, and invariant checklists, see [Module Test Suites (health, ingress, checkpoint)](#4.3).

Sources: `tests/thalamic_brainstem_smoke.rs:154-189`, `src/ingress/corpus.rs:16-18`
