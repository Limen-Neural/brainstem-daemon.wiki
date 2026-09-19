# Glossary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Term | Definition | Pointer |
|------|------------|---------|
| **brainstem-daemon** | Crate / library name for the headless SNN runtime | `Cargo.toml` |
| **brainstem-daemon** | Binary name | `src/bin/brainstem_daemon.rs` |
| **BrainstemDaemon** | Runtime struct: config + registry + backend | `daemon.rs` |
| **DaemonConfig** | TOML-deserialized configuration | `daemon.rs` |
| **ServiceRegistry** | Map of enabled logical service names | `registry.rs` |
| **StimulusSource** | Trait: produce per-tick `IngressPacket` | `backend.rs` |
| **SpikeSink** | Trait: emit spike batches | `backend.rs` |
| **BackendPair** | Boxed source + sink | `backend.rs` |
| **Stub backend** | Empty ingress + no-op egress; default for library | `BackendPair::stub` |
| **corpus-ipc feature** | Optional ZMQ/spine integration | `Cargo.toml` features |
| **Spine** | ZMQ ports for stimuli in / spikes out | `spine_sub_port` / `spine_pub_port` |
| **IngressPacket** | Stimuli + optional modulators | `backend.rs` |
| **SpikeEvent** | Local spike: channel, time, strength | `backend.rs` |
| **NeuroModulators** | dopamine, cortisol, acetylcholine, tempo, … | `neuromod` |
| **LIF / Izhikevich** | Neuron model counts in config | `lif_count`, `izh_count` |
| **tick_rate_hz** | Simulation loop frequency | config + `run()` |
| **Readout env** | `SPIKENAUT_ZMQ_READOUT_IPC` / `CORPUS_IPC_ZMQ_READOUT_IPC` | binary + const |
| **plasticity-lab** | Training project (not this crate) | boundary docs |

## Numeric Limits

| Limit | Value / rule |
|-------|----------------|
| Neuron total | `lif_count + izh_count ≤ u16::MAX` |
| Tick rate | `1..=1_000_000` Hz at run |
| Spike channel | `u16` |

## See Also

- [Home](Home)
- [Role and Boundaries](Role-and-Boundaries)
- [Public API](Public-API)

---

*Last updated: 2026-09-18*
*Updated by: Devin (Cognition)*
*Package tip reference: `45beb52` (main)*
