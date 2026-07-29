# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Runtime Model

```text
                    ┌─────────────────────────────┐
  CLI / library ──► │     BrainstemDaemon         │
                    │  config + registry + backend │
                    └─────────────┬───────────────┘
                                  │ run()
                                  ▼
              ┌──────────────────────────────────────┐
              │  tokio current_thread + interval      │
              │  tick_rate_hz (MissedTickBehavior::Skip) │
              └──────────────────┬───────────────────┘
                                 │ each tick
                                 ▼
         StimulusSource.next_ingress()
                    │
                    ▼
         decode_inputs → stimuli[] + NeuroModulators
                    │
                    ▼
         neuromod::SpikingNetwork::step
                    │
                    ▼
         SpikeEvent[] (channel u16, time, strength)
                    │
                    ▼
         SpikeSink.emit(batch, batch_time)
```

## Ownership Split

| Component | Owns |
|-----------|------|
| **Library** | Config parse, registry, tick orchestration, neuron-count validation, stub default |
| **Binary** | CLI, default config path, env vars for ZMQ readout, constructing live `BackendPair` when feature on |
| **Backend pair** | All network sockets / IPC (or no-ops in stub) |
| **neuromod** | Neuron models and `step` dynamics |

Library `BrainstemDaemon::new` **always** injects `BackendPair::stub()`, even if compiled with `corpus-ipc`. This is intentional for the temporary decoupling phase: only the binary (or advanced callers) wire a real ZMQ pair via `try_with_backend` / `with_backend`.

## Async Shape

- Single-threaded Tokio runtime (`new_current_thread`).
- `select!` between ticker and `signal::ctrl_c()`.
- Exclusive `&mut` access to source/sink — traits require `Send`, not `Sync`.
- On shutdown: `sink.flush()` then `source.shutdown()` (warn on error).

## Neuron / Channel Model

```text
SpikingNetwork::with_dimensions(lif_count, izh_count, channels)
```

- Stimulus buffer length = `channels`.
- Spike IDs from the network are converted with `u16::try_from`; IDs that do not fit are dropped with a warning.
- Construction rejects `lif_count + izh_count > u16::MAX` (and `usize` overflow) so published channel indices stay representable.

## Related

- [Tick Loop](Tick-Loop)
- [Backend I/O](Backend-IO)
- [Configuration](Configuration)

---

*Last updated: July 28, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `8176c58` (main)*
