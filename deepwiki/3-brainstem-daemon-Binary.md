<!-- DeepWiki source=Limen-Neural/brainstem-daemon branch=main locale=en commit=45beb527 generated_at=2026-09-19T01:06:30.486181 -->

# brainstem-daemon Binary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/bin/brainstem_daemon.rs](src/bin/brainstem_daemon.rs)

</details>



The `brainstem-daemon` binary is the headless executable entry point for the `brainstem-daemon` engine. It provides the Command Line Interface (CLI), manages the high-level initialization sequence of the Spiking Neural Network (SNN) environment, enforces fail-closed model loading guarantees, and handles the selection of communication backends based on compile-time features.

## CLI Interface and Configuration Loading

The binary utilizes `clap` for argument parsing [src/bin/brainstem_daemon.rs:19-26](). It primarily facilitates the location of the `DaemonConfig` TOML file, which defines the network architecture and operational parameters.

| Argument | Flag | Description | Default |
| :--- | :--- | :--- | :--- |
| `config` | `-c`, `--config` | Path to the configuration TOML file | `~/.config/soma/daemon.toml` |
| `version` | `-V`, `--version` | Prints version information | N/A |
| `help` | `-h`, `--help` | Prints help information | N/A |

The default configuration path is determined using `dirs::config_dir()`, typically resolving to `~/.config/soma/daemon.toml` on Linux systems [src/bin/brainstem_daemon.rs:28-32]().

For details on configuration fields, see [Configuration Reference (DaemonConfig)](#3.2).

Sources: [src/bin/brainstem_daemon.rs:19-32]()

## Initialization Sequence

The `main` function follows a strict synchronous-to-asynchronous handoff to ensure the environment is correctly configured before the simulation loop begins.

### 1. Bootstrapping
The process begins by parsing CLI arguments and loading the `DaemonConfig` [src/bin/brainstem_daemon.rs:34-42](). If the `corpus-ipc` feature is enabled, the binary sets global environment variables (`CORPUS_IPC_READOUT_ENV` and `LEGACY_SPIKENAUT_READOUT_ENV`) to define the ZeroMQ SUB endpoints for the underlying IPC library [src/bin/brainstem_daemon.rs:48-56]().

### 2. Runtime Setup
A `tokio` runtime is initialized using the `current_thread` scheduler [src/bin/brainstem_daemon.rs:58-60](). This is optimized for the daemon's tick-based architecture where predictable timing on a single core is preferred over multi-threaded context switching.

### 3. Fail-Closed Model Restoration
Before binding network sockets, the daemon invokes `brainstem_daemon::restore_network(&cfg)` to validate and load the spiking network model [src/bin/brainstem_daemon.rs:73-77](). If the sidecar is missing or invalid, the process aborts immediately.

### 4. Backend Selection and Execution
The `run` function determines which `BackendPair` to inject into the daemon [src/bin/brainstem_daemon.rs:78-115](). When `corpus-ipc` is enabled, a `ZmqStimulusSource` and a `ZmqSpikeSink` bound to `spine_pub_port` are constructed [src/bin/brainstem_daemon.rs:79-108](); otherwise, a stub backend is used [src/bin/brainstem_daemon.rs:111-115](). Finally, `BrainstemDaemon` is instantiated via `try_with_backend` and run with the pre-restored network [src/bin/brainstem_daemon.rs:117-120]().

For details on the startup flow, see [Entry Point and Initialization Sequence](#3.1).

Sources: [src/bin/brainstem_daemon.rs:34-120]()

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
    RUNTIME --> RESTORE
    RESTORE --> DAEMON
    DAEMON --> RUN
```
Sources: [src/bin/brainstem_daemon.rs:19-62](), [src/bin/brainstem_daemon.rs:73-120]()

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
    SINK -- "pub_socket.bind()" --> PUB_SOCK
    PUB_SOCK -- "spine_pub_port" --> SPIKE
```
Sources: [src/bin/brainstem_daemon.rs:48-56](), [src/bin/brainstem_daemon.rs:78-110]()

For details on the ZeroMQ wire format and port model, see [IPC Interface (corpus-ipc and ZeroMQ)](#3.3).

## Related Pages
*   [Entry Point and Initialization Sequence](#3.1) — Detailed walkthrough of `brainstem_daemon.rs`.
*   [Configuration Reference (DaemonConfig)](#3.2) — Full TOML schema and validation rules.
*   [IPC Interface (corpus-ipc and ZeroMQ)](#3.3) — Technical details of the spine communication layer.
