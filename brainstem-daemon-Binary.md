# brainstem-daemon Binary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*
*Refreshed 2026-09-16 by KAI @ `45beb52`*

Entry: `src/bin/brainstem_daemon.rs`. Thin wrapper over the library.
(Renamed from `brainstem-daemon` / `src/bin/brainstem_daemon.rs` in #37; the config
directory `soma/daemon.toml` and the CLI `about` text were not renamed.)

## CLI

```text
brainstem-daemon [--config <path>]
```

| Flag | Default |
|------|---------|
| `--config` / `-c` | `dirs::config_dir()/soma/daemon.toml` or `./soma/daemon.toml` |

Uses `clap` derive; `--version` / `--help` available.

## Startup Sequence

1. Parse CLI; resolve config path.
2. `DaemonConfig::load` — print error and `exit(1)` on failure.
3. **If `corpus-ipc` feature:** set env (before threads):
   - `SPIKENAUT_ZMQ_READOUT_IPC` = `tcp://127.0.0.1:{spine_sub_port}`
   - `CORPUS_IPC_ZMQ_READOUT_IPC` = same (compatibility; unused by the pinned corpus-ipc)
   (uses `unsafe set_var` only before other threads exist.)
4. Build single-thread Tokio runtime; `block_on(run)`.
5. Init `tracing_subscriber` with `cfg.log_level`.
6. Build `BackendPair`:
   - **feature on:** `ZmqStimulusSource::with_channels`, `initialize(model_path)`, bind PUB on `spine_pub_port`, wrap `ZmqSpikeSink`
   - **feature off:** `BackendPair::stub()`
7. `BrainstemDaemon::try_with_backend` then `daemon.run().await`.

## Graceful shutdown (#37)

`run()` multiplexes the tick interval against a `shutdown_signal()` future:
**`SIGINT` (Ctrl-C) on every platform, plus `SIGTERM`** (the default
`systemctl stop` / `kill` signal) **on Unix**. On receipt:

1. Break the tick loop (`info!("Termination signal received, shutting down")`)
2. `backend.sink.flush()`
3. `backend.source.shutdown()`
4. Return `Ok(())`

Windows has no `SIGTERM`; Ctrl-C is the only trigger there.

## Systemd (user unit sketch)

From README (Fedora-style):

```ini
[Unit]
Description=Brainstem Spiking Network Daemon
After=network.target

[Service]
ExecStart=%h/.cargo/bin/brainstem-daemon --config %h/.config/soma/daemon.toml
Restart=on-failure
Environment=RUST_LOG=info

[Install]
WantedBy=default.target
```

SELinux: allow TCP 5555/5556 as `user_tcp_port_t` if enforcing; restorecon on `~/.config/soma`.

## Related

- [Getting Started](Getting-Started)
- [Configuration](Configuration)
- [Backend I/O](Backend-IO)

---

*Last updated: 2026-09-18*
*Updated by: Devin (Cognition)*
*Package tip reference: `45beb52` (main)*
