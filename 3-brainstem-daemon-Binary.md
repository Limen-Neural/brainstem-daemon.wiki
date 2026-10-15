
# brainstem-daemon Binary

*Checked against `main` @ `57a3af6` (0.3.0).*

<details>
<summary>Relevant source files</summary>


- [src/bin/brainstem_daemon.rs](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs)

</details>



The `brainstem-daemon` binary is the headless executable entry point for the `brainstem-daemon` engine. It provides the Command Line Interface (CLI), manages the high-level initialization sequence of the Spiking Neural Network (SNN) environment, enforces fail-closed model loading guarantees, and handles the selection of communication backends based on compile-time features.

## CLI Interface and Configuration Loading

The binary utilizes `clap` for argument parsing [src/bin/brainstem_daemon.rs:18-25](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs#L18-L25). It primarily facilitates the location of the `DaemonConfig` TOML file, which defines the network architecture and operational parameters.

| Argument | Flag | Description | Default |
| :--- | :--- | :--- | :--- |
| `config` | `-c`, `--config` | Path to the configuration TOML file | `dirs::config_dir()/soma/daemon.toml` |
| `version` | `-V`, `--version` | Prints `brainstem-daemon <version>` (checked by the packaged-release gate) | N/A |
| `help` | `-h`, `--help` | Prints help information | N/A |

The default configuration path is determined using `dirs::config_dir()`, typically resolving to `~/.config/soma/daemon.toml` on Linux, or `./soma/daemon.toml` when the platform has no config directory [src/bin/brainstem_daemon.rs:27-31](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs#L27-L31).

For details on configuration fields, see [Configuration Reference (DaemonConfig)](3.2-Configuration-Reference-DaemonConfig).

Sources: [src/bin/brainstem_daemon.rs:18-31](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs#L18-L31)

## Initialization Sequence

The `main` function follows a strict synchronous-to-asynchronous handoff to ensure the environment is correctly configured before the simulation loop begins.

### 1. Bootstrapping
The process begins by parsing CLI arguments and loading the `DaemonConfig` [src/bin/brainstem_daemon.rs:33-40](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs#L33-L40). If the `corpus-ipc` feature is enabled, the binary sets global environment variables (`CORPUS_IPC_READOUT_ENV` and `LEGACY_SPIKENAUT_READOUT_ENV`) to define the ZeroMQ SUB endpoints for the underlying IPC library [src/bin/brainstem_daemon.rs:47-55](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs#L47-L55).

### 2. Runtime Setup
A `tokio` runtime is initialized using the `current_thread` scheduler [src/bin/brainstem_daemon.rs:57-59](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs#L57-L59). This is optimized for the daemon's tick-based architecture where predictable timing on a single core is preferred over multi-threaded context switching.

### 2a. Log filter
Inside `run`, the binary resolves the filter with `logging::resolve_filter(&cfg.log_level, RUST_LOG)`. A valid `RUST_LOG` overrides the TOML level. An invalid one prints one diagnostic to stderr and falls back. Only then does it initialise `tracing_subscriber` ([src/bin/brainstem_daemon.rs:63-75](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs#L63-L75), [2.8](2.8-Logging-and-Tick-Diagnostics)).

### 3. Fail-Closed Model Restoration
Before binding network sockets, the daemon invokes `brainstem_daemon::restore_network(&cfg)` to validate and load the spiking network model [src/bin/brainstem_daemon.rs:77-80](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs#L77-L80). If the sidecar is missing or invalid, the process exits with status 1 and the context `invalid or missing Spikenaut checkpoint`. The packaged-release gate checks this for both missing and corrupt files ([5.6](5.6-Packaged-Release-Qualification)).

### 4. Backend Selection and Execution
The `run` function determines which `BackendPair` to inject into the daemon [src/bin/brainstem_daemon.rs:82-134](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs#L82-L134). When `corpus-ipc` is enabled, the binary builds a `ZmqStimulusSource::with_channels(cfg.channels)` and a PUB socket. It sets `SNDHWM` (`spine_pub_sndhwm`) and `LINGER` (`spine_pub_linger_ms`), binds `pub_endpoint(spine_pub_bind_host, spine_pub_port)` (loopback by default), and wraps the socket in `ZmqSpikeSink::with_policy(socket, spine_pub_send_empty_batches)` ([3.4](3.4-PUB-Egress-Lifecycle-Bind-Defaults-and-Loss-Semantics)) [src/bin/brainstem_daemon.rs:83-127](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs#L83-L127); otherwise, a stub backend is used [src/bin/brainstem_daemon.rs:130-134](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs#L130-L134). Finally, `BrainstemDaemon` is instantiated via `try_with_backend` and run with the pre-restored network [src/bin/brainstem_daemon.rs:136-139](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs#L136-L139).

For details on the startup flow, see [Entry Point and Initialization Sequence](3.1-Entry-Point-and-Initialization-Sequence).

Sources: [src/bin/brainstem_daemon.rs:33-139](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs#L33-L139)

## System Component Mapping

The following diagram maps the logical system components to the specific code entities initialized within the binary.

### Binary to Code Entity Map
```mermaid
graph TD
    subgraph "CLI Space"
        CLI["Cli Struct"]
    end

    subgraph "Initialization Logic (src/bin/brainstem_daemon.rs)"
        PARSE["main() / Cli::parse()"]
        LOAD["DaemonConfig::load()"]
        ENV["set_var(CORPUS_IPC_READOUT_ENV)"]
        RUNTIME["tokio::runtime::Builder"]
        RESTORE["brainstem_daemon::restore_network"]
    end

    subgraph "Daemon Core (src/daemon.rs)"
        DAEMON["BrainstemDaemon"]
        RUN["run_with_restored_network()"]
    end

    CLI --> PARSE
    PARSE --> LOAD
    LOAD --> ENV
    ENV --> RUNTIME
    RUNTIME --> FILTER["logging::resolve_filter + tracing init"]
    FILTER --> RESTORE
    RESTORE --> DAEMON
    DAEMON --> RUN
```
Sources: [src/bin/brainstem_daemon.rs:18-61](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs#L18-L61), [src/bin/brainstem_daemon.rs:77-139](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs#L77-L139)

## IPC and Backend Integration

The binary acts as the glue between the SNN engine and the outside world. When compiled with `feature = "corpus-ipc"`, it manages the lifecycle of ZeroMQ sockets that connect the daemon to the broader Limen-Neural ecosystem.

### Data Flow Overview
```mermaid
graph LR
    subgraph "External IPC"
        STIM["Stimulus (ZMQ SUB)"]
        SPIKE["Spikes (ZMQ PUB)"]
    end

    subgraph "brainstem-daemon Binary"
        SOURCE["ZmqStimulusSource"]
        SINK["ZmqSpikeSink"]
        PUB_SOCK["zmq::PUB Socket"]
    end

    subgraph "Core Engine"
        NET["SpikingNetwork"]
    end

    STIM -- "spine_sub_port" --> SOURCE
    SOURCE -- "initialize" --> NET
    NET --> SINK
    SINK -- "send (SNDHWM, LINGER set before bind)" --> PUB_SOCK
    PUB_SOCK -- "tcp://spine_pub_bind_host:spine_pub_port" --> SPIKE
```
Sources: [src/bin/brainstem_daemon.rs:47-55](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs#L47-L55), [src/bin/brainstem_daemon.rs:82-128](https://github.com/Limen-Neural/brainstem-daemon/blob/main/src/bin/brainstem_daemon.rs#L82-L128)

For details on the ZeroMQ wire format and port model, see [IPC Interface (corpus-ipc and ZeroMQ)](3.3-IPC-Interface-corpus-ipc-and-ZeroMQ).

## Related Pages
*   [Entry Point and Initialization Sequence](3.1-Entry-Point-and-Initialization-Sequence) — Detailed walkthrough of `brainstem_daemon.rs`.
*   [Configuration Reference (DaemonConfig)](3.2-Configuration-Reference-DaemonConfig) — Full TOML schema and validation rules.
*   [IPC Interface (corpus-ipc and ZeroMQ)](3.3-IPC-Interface-corpus-ipc-and-ZeroMQ) — Technical details of the spine communication layer.
*   [PUB Egress Lifecycle, Bind Defaults, and Loss Semantics](3.4-PUB-Egress-Lifecycle-Bind-Defaults-and-Loss-Semantics) — SNDHWM, LINGER, bind host, empty-batch policy, `SinkSendStats`.
