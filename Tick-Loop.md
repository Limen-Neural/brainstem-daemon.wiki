# Tick Loop

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Core orchestration in `src/daemon.rs` (`run_tick` + `BrainstemDaemon::run`).

## Interval Setup

```text
tick_duration = 1e9 ns / tick_rate_hz
MissedTickBehavior::Skip
```

Invalid `tick_rate_hz` (`0` or `> 1_000_000`) aborts `run()` with an error.

## Per-Tick Pipeline

1. **Ingress** — `source.next_ingress()`
   - `Ok(Some(packet))` → use packet
   - `Ok(None)` → empty stimuli packet, still step
   - `Err` → warn and **return early** (no step/emit this tick)
2. **Decode** — `decode_inputs(packet, &mut stimuli)`
   - Copy min(len) floats into channel buffer; zero-fill remainder
   - Modulators: if `Some` and `len >= 4`, map to `NeuroModulators { dopamine, cortisol, acetylcholine, tempo, aux_dopamine: 0 }`
   - Else `NeuroModulators::default()`
3. **Network** — `network.step(stimuli, &modulators)`
   - On error: log and return early
4. **Encode spikes** — map neuron indices → `SpikeEvent { channel: u16, time, strength: 1.0 }`
   - Shared wall-clock millis truncated into `u32` for `time`
   - Drop IDs that do not fit `u16` (warn)
5. **Emit** — `sink.emit(spike_buf, now)` even if empty (stable per-tick cadence for consumers/tests)

## Shutdown

On a termination signal — **`SIGINT` (Ctrl-C) on every platform, plus
`SIGTERM`** (the default `systemctl stop` / `kill` signal) **on Unix** (#37):

1. Break loop
2. `backend.sink.flush()`
3. `backend.source.shutdown()`
4. Return `Ok(())`

## Test Hook

`run_tick_for_test` is `pub(crate)` under `#[cfg(test)]` so unit tests drive one tick without exposing `run_tick` publicly.

## Related

- [Backend I/O](Backend-IO)
- [Architecture](Architecture)

---

*Last updated: 2026-09-18*
*Updated by: Devin (Cognition)*
*Package tip reference: `45beb52` (main)*
