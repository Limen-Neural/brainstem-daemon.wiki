
# Testing and Fault Injection

*Checked against `main` @ `57a3af6` (0.3.0).*

<details>
<summary>Relevant source files</summary>


- [src/runtime/mod.rs](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/runtime/mod.rs)
- [tests/fixtures/thalamic_producer.rs](https://github.com/Limen-Neural/brainstem-daemon/blob/main/tests/fixtures/thalamic_producer.rs)
- [tests/thalamic_brainstem_smoke.rs](https://github.com/Limen-Neural/brainstem-daemon/blob/main/tests/thalamic_brainstem_smoke.rs)

</details>



## Purpose and Scope

This page provides a high-level overview of the testing and fault-injection strategy employed in `brainstem-daemon`. The test architecture combines colocated module unit tests, a deterministic CPU-only runtime harness for fault injection and restart validation, and an end-to-end thalamic integration smoke test suite [tests/thalamic_brainstem_smoke.rs:4-6](https://github.com/Limen-Neural/brainstem-daemon/blob/main/tests/thalamic_brainstem_smoke.rs#L4-L6), [src/runtime/mod.rs:4-9](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/runtime/mod.rs#L4-L9). 

As a parent page, this document outlines the major testing subsystems. For deep technical details, specific implementations, and matrix behaviors, refer to the child pages linked below:
- Deterministic Runtime Harness: See [Deterministic Runtime Harness](4.1-Deterministic-Runtime-Harness)
- Thalamic Integration Smoke Test: See [Thalamic Integration Smoke Test](4.2-Thalamic-Integration-Smoke-Test)
- Module Test Suites: See [Module Test Suites (health, ingress, checkpoint)](4.3-Module-Test-Suites-health-ingress-checkpoint)
- Non-Finite Ingress and PUB Regression Tests: See [Non-Finite Ingress and PUB Regression Tests](4.4-Non-Finite-Ingress-and-PUB-Regression-Tests) *(new in 0.3.0)*

Sources: [tests/thalamic_brainstem_smoke.rs:4-6](https://github.com/Limen-Neural/brainstem-daemon/blob/main/tests/thalamic_brainstem_smoke.rs#L4-L6), [src/runtime/mod.rs:4-9](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/runtime/mod.rs#L4-L9)

---

## 4.1. Deterministic Runtime Harness

The `src/runtime` module implements a deterministic, CPU-only fake-clock and fake-core harness (`RuntimeHarness`) designed to validate daemon restart semantics and fault recovery [src/runtime/mod.rs:4-12](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/runtime/mod.rs#L4-L12). While the live `BrainstemDaemon` tick loop relies on wall-clock `tokio` time, the runtime harness pins initialization, checkpoint validation, ingress ingestion, tick execution, metric publishing, and shutdown behaviors against a seed matrix (`FAULT_SEEDS`) [src/runtime/mod.rs:4-9](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/runtime/mod.rs#L4-L9), [src/runtime/mod.rs:95](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/runtime/mod.rs#L95).

The durable state mechanism (`DurableStore`) tracks session monotonicity and in-flight markers to ensure safe crash recovery [src/runtime/mod.rs:13-28](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/runtime/mod.rs#L13-L28). Fault injection points (`FaultPoint`) wrap operational boundaries (`Boundary`) to simulate closed channels, malformed checkpoints, core step errors, backpressure timeouts, and interrupted shutdowns [src/runtime/mod.rs:44-92](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/runtime/mod.rs#L44-L92).

For detailed coverage of fake clocks, fakes, durable state records, and fault injection matrices, see [Deterministic Runtime Harness](4.1-Deterministic-Runtime-Harness).

Sources: [src/runtime/mod.rs:4-12](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/runtime/mod.rs#L4-L12), [src/runtime/mod.rs:44-92](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/runtime/mod.rs#L44-L92), [src/runtime/mod.rs:95](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/runtime/mod.rs#L95)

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
Sources: [src/runtime/mod.rs:36-41](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/runtime/mod.rs#L36-L41), [src/runtime/mod.rs:57-65](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/runtime/mod.rs#L57-L65)

---

## 4.2. Thalamic Integration Smoke Test

The integration smoke test suite (`tests/thalamic_brainstem_smoke.rs`) verifies end-to-end telemetry flow from a simulated thalamic producer (`ThalamicProducer`) through `corpus-ipc` framing into the brainstem runtime [tests/thalamic_brainstem_smoke.rs:4-23](https://github.com/Limen-Neural/brainstem-daemon/blob/main/tests/thalamic_brainstem_smoke.rs#L4-L23). 

The test harness uses test doubles such as `QueuedStimulusSource` and `CaptureTransport` to inspect serialized frame transmission and mock packet delivery without requiring live ZeroMQ sockets [tests/thalamic_brainstem_smoke.rs:55-82](https://github.com/Limen-Neural/brainstem-daemon/blob/main/tests/thalamic_brainstem_smoke.rs#L55-L82). Fixtures ensure that thermal and hardware-safety logic (`ThalamicProducer::safety_tick`) remain strictly decoupled from spiking network instances (`SpikingNetwork`) [tests/fixtures/thalamic_producer.rs:6-10](https://github.com/Limen-Neural/brainstem-daemon/blob/main/tests/fixtures/thalamic_producer.rs#L6-L10).

For detailed mechanics of test doubles, batch encoding, sidecar validation, and safety-isolation assertions across restarts, see [Thalamic Integration Smoke Test](4.2-Thalamic-Integration-Smoke-Test).

Sources: [tests/thalamic_brainstem_smoke.rs:4-23](https://github.com/Limen-Neural/brainstem-daemon/blob/main/tests/thalamic_brainstem_smoke.rs#L4-L23), [tests/fixtures/thalamic_producer.rs:6-10](https://github.com/Limen-Neural/brainstem-daemon/blob/main/tests/fixtures/thalamic_producer.rs#L6-L10)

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
Sources: [tests/thalamic_brainstem_smoke.rs:55-82](https://github.com/Limen-Neural/brainstem-daemon/blob/main/tests/thalamic_brainstem_smoke.rs#L55-L82), [tests/fixtures/thalamic_producer.rs:73-78](https://github.com/Limen-Neural/brainstem-daemon/blob/main/tests/fixtures/thalamic_producer.rs#L73-L78)

---

## 4.3. Module Test Suites (Health, Ingress, Checkpoint)

Individual crates and internal modules maintain colocated test suites that assert core behavioral invariants before integration:
- **Health Subsystem:** Asserts state machine phase transitions, reason code mapping, and liveness contracts [src/health/tests.rs](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/health/tests.rs) (see child page).
- **Ingress Subsystem:** Validates bounded queue overflow policies (`OverflowPolicy`), channel isolation, and `corpus-ipc` schema token checks (`STIMULUS_SCHEMA`) [src/ingress/corpus.rs:17-18](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/ingress/corpus.rs#L17-L18).
- **Checkpoint Subsystem:** Verifies Distill sidecar restore rules, sha2 hashing, finiteness checks, and live-mode fail-closed gates [src/checkpoint](https://github.com/Limen-Neural/brainstem-daemon/tree/main/src/checkpoint).

For detailed code walkthroughs of per-module test suites, assertion macros, and invariant checklists, see [Module Test Suites (health, ingress, checkpoint)](4.3-Module-Test-Suites-health-ingress-checkpoint).

Sources: [tests/thalamic_brainstem_smoke.rs:158-192](https://github.com/Limen-Neural/brainstem-daemon/blob/main/tests/thalamic_brainstem_smoke.rs#L158-L192), [src/ingress/corpus.rs:17-18](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/ingress/corpus.rs#L17-L18)

---

## 4.4. Non-Finite Ingress and PUB Regression Tests

0.3.0 added a regression layer for the bugs fixed after `45beb52`:

- non-finite ingress on every path (#72, #73) and recovery after rejection (LIM-1322, #80), in `src/daemon.rs` with a shared `TickFixture`
- typed-IPC non-finite tests in `src/ingress/corpus.rs`
- held-modulator safety in `src/backend.rs`
- bounded receive/emit diagnostics (#64)
- `log_level` / `RUST_LOG` resolution (`src/logging.rs`)
- `DaemonConfig` PUB-option validation and `pub_endpoint` (`src/config.rs`)
- seven real-socket ZeroMQ PUB tests for the empty-batch policy, unobservable subscriber loss, and bounded `LINGER` teardown (#74)

For the full list and per-file counts at `57a3af6`, see [Non-Finite Ingress and PUB Regression Tests](4.4-Non-Finite-Ingress-and-PUB-Regression-Tests).

The packaged-release CI job also runs the full test suite against the **extracted `.crate`**, in both stub and `corpus-ipc` modes ([5.6](5.6-Packaged-Release-Qualification)).

Sources: [src/daemon.rs:1500-2210](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/daemon.rs#L1500-L2210), [src/backend.rs:560-950](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/backend.rs#L560-L950)

---

## 4.5. Usefulness Experiment

#94 (`6bf26dc`, issue #70) added a pre-registered experiment under `experiments/usefulness/` that runs the daemon (live and simulation) and a direct `SpikingNetwork::step` baseline on a synthetic 16-neuron fixture, checks per-tick spike equality against an independent Python reference, and measures latency, throughput, memory, and ZeroMQ end-to-end delivery through the real binary. It is not a test target and not part of CI or release qualification. The committed run at `d3f3693` passed every pre-registered check (daemon-live p99 under 3 µs per tick). See [Usefulness Experiment](4.5-Usefulness-Experiment).
