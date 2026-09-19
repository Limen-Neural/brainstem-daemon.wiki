<!-- DeepWiki source=Limen-Neural/brainstem-daemon branch=main locale=en commit=45beb527 generated_at=2026-09-19T01:06:30.486181 -->

# Build, Deployment, and Infrastructure

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [Cargo.toml](Cargo.toml)
- [Dockerfile](Dockerfile)
- [docs/ci.md](docs/ci.md)

</details>



This page provides a high-level overview of the `brainstem-daemon` build system, containerization strategy, CI/CD pipelines, local review gates, and production deployment procedures. The project targets reproducible builds using Rust 1.98.1 and supports both lightweight core execution and feature-rich IPC via ZeroMQ.

For detailed technical references, see the child pages:
- Cargo Manifest, Profiles, and Feature Flags: [Cargo Manifest, Profiles, and Feature Flags](#5.1)
- Docker Build and Containerization: [Docker Build and Containerization](#5.2)
- CI/CD Pipelines and Code Quality: [CI/CD Pipelines and Code Quality](#5.3)
- Local Review Gate and Contributor Workflow: [Local Review Gate and Contributor Workflow](#5.4)
- systemd Deployment and SELinux: [systemd Deployment and SELinux](#5.5)

## Infrastructure and Build Overview

The infrastructure for `brainstem-daemon` relies on standard Rust tooling configured for deterministic builds and strict linting. The build process guarantees that the binary is optimized for high-frequency inference while maintaining an isolated security perimeter.

Infrastructure to Code Mapping:
```mermaid
graph TD
    subgraph "Natural Language Space"
        B["Build System"]
        D["Containerization"]
        C["CI/CD Workflows"]
        S["Production Deployment"]
    end

    subgraph "Code Entity Space"
        B --- Cargo["Cargo.toml"]
        D --- DOCKER["Dockerfile"]
        C --- GHA[".github/workflows/ci.yml"]
        S --- BIN["src/bin/brainstem_daemon.rs"]
    end

    Cargo -.->|defines| FEAT["corpus-ipc feature"]
    DOCKER -.->|compiles| BIN
    GHA -.->|runs| CLIPPY["cargo clippy --all-features"]
```
Sources: [Cargo.toml:1-55](), [Dockerfile:1-60](), [docs/ci.md:1-23]()

## Cargo Manifest, Profiles, and Feature Flags

The project relies on `Cargo.toml` to manage metadata, minimum supported Rust version (MSRV) pinning, and optional features. The MSRV is strictly pinned to `1.98.1` across `Cargo.toml`, `rust-toolchain.toml`, and CI configurations [Cargo.toml:1-7](). 

Key aspects covered in detail on the child page include:
*   **Dependencies:** Core dependencies such as `neuromod` (0.6.0), `tokio`, `clap`, and `serde`, alongside optional ZeroMQ and `corpus-ipc` dependencies [Cargo.toml:32-47]().
*   **Build Profiles:** Customized profiles (`dev`, `release`, `release-with-debug`, `test`, `bench`) tailored for inference performance, arithmetic safety, and profiling [Cargo.toml:60-98]().

For details, see [Cargo Manifest, Profiles, and Feature Flags](#5.1).

Sources: [Cargo.toml:1-98]()

## Docker Build and Containerization

Containerization is managed via a multi-stage `Dockerfile` based on `rust:1.98.1-bookworm` [Dockerfile:1-10](). The build setup separates lightweight core builds from full ZeroMQ-enabled builds.

Containerization Pipeline Mapping:
```mermaid
graph LR
    subgraph "Dockerfile Stages"
        BASE["base(rust:1.98.1-bookworm)"]
        CORE["core(cargo_check_core)"]
        FULL["full(cargo_check_full)"]
        FINAL["final(USER_appuser)"]
    end

    BASE --> CORE
    BASE --> FULL
    FULL --> FINAL

    subgraph "Code Entities"
        BASE --- ZMQ["libzmq3-dev"]
        FINAL --- BIN["/app/target/release/brainstem-daemon"]
    end
```
Sources: [Dockerfile:1-60]()

*   **Caching and Security:** Dependencies are fetched prior to source copying to maximize layer caching [Dockerfile:20-27](). The production image executes under a non-root user (`appuser`, UID 10001) [Dockerfile:47-58]().

For details, see [Docker Build and Containerization](#5.2).

Sources: [Dockerfile:1-60]()

## CI/CD Pipelines and Code Quality

Automated workflows ensure that all patches comply with project standards. GitHub Actions (`.github/workflows/ci.yml`) executes matrix builds covering stub environments and optional `corpus-ipc` feature sets across multiple operating systems [docs/ci.md:1-23]().

*   **Checks:** Linting uses `cargo clippy` with a `-D warnings` policy, alongside formatting validations via `cargo fmt --check` [docs/ci.md:11-18]() [Dockerfile:34-36]().
*   **Static Analysis:** Integration with analysis suites (Qodana, Codacy, DeepSource) enforces license hygiene and code quality metrics.

For details, see [CI/CD Pipelines and Code Quality](#5.3).

Sources: [docs/ci.md:1-40]()

## Local Review Gate and Contributor Workflow

Before submitting changes, contributors must execute a mandatory set of validation commands outlined in `REVIEW.md` and `AGENTS.md`. 

*   **Review Gates:** Includes strict verification of MSRV synchronization across files, execution of stub and corpus-ipc test matrices, and diff hygiene checks [docs/ci.md:35-40]().

For details, see [Local Review Gate and Contributor Workflow](#5.4).

Sources: [docs/ci.md:35-40]()

## systemd Deployment and SELinux

Production deployments target Linux environments (such as Fedora-based systems) where `brainstem-daemon` runs as a `systemd` user service.

*   **Security & Networking:** Environments running ZeroMQ spine ports (`5555`/`5556`) require specific SELinux policies to permit socket binding and file access within standard configuration directories (`~/.config/soma/`).

For details, see [systemd Deployment and SELinux](#5.5).

Sources: [Cargo.toml:1-55]()
