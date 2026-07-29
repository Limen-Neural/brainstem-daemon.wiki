# Role and Boundaries

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`brainstem-daemon` is the **headless runtime process** for the Limen SNN stack. It owns inference-time execution, stimulus ingestion, spike publication, and applying neuromodulator inputs during `SpikingNetwork::step`. It does **not** own training, trading, mining, or hardware control.

## Ownership Matrix

| Concern | Owned by brainstem-daemon | Not owned |
|---------|---------------------------|-----------|
| Purpose | Run `neuromod::SpikingNetwork` in a headless loop; ingest stimuli; publish spikes | Training/weight optimization; hardware I/O; business logic |
| Configuration | `DaemonConfig` TOML; config-driven `ServiceRegistry` | Hardcoded trading/mining service names |
| Networking | Optional ZeroMQ PUB/SUB via pluggable backends | Direct exchange adapters; market-data feeds |
| Dependencies | `neuromod`, optional `corpus-ipc`/`zmq`, tokio, serde, tracing, clap | Exchange/mining adapters; GPU drivers; optimizers |

## Sibling Projects

| Project | Relationship |
|---------|--------------|
| **neuromod** | Core SNN library; daemon configures dims and calls `step` |
| **limbic-critic** | Expected to send critic / neuromodulator signals on ingress |
| **silicon-bridge** | Consumes outbound spike stream; daemon is unaware of consumers |
| **corpus-ipc** | Optional IPC fabric / ZMQ brain backend |
| **plasticity-lab** | Training and plasticity experiments |
| **Spikenaut-Hardware** | Physical hardware — out of scope (logical spikes only) |
| **LiquidCortex.jl** | Separate GPU LSM path; not a hard dependency |

## Allowed Dependencies

- `neuromod`
- `corpus-ipc` (optional feature) + `zmq`
- `tokio`, `serde`, `toml`, `tracing`, `clap`, `anyhow`, `dirs`

## Forbidden Domains

- Trading or mining exchange adapters
- Hardware-control / GPIO / firmware crates
- Weight-training / optimizer frameworks

## Temporary Decoupling

- `corpus-ipc` / `zmq` are **off by default** so core builds need no system ZeroMQ.
- Library default backend is always stub; binary wires live ZMQ when feature-enabled.
- `neuromod` remains required for now (optionalization tracked in issues #15–19).

---

*Last updated: July 28, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `8176c58` (main)*
