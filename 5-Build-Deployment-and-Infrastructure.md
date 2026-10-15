
# Build, Deployment, and Infrastructure

*Checked against `main` @ `57a3af6` (0.3.0).*

<details>
<summary>Relevant source files</summary>


- [Cargo.toml](https://github.com/Limen-Neural/brainstem-daemon/blob/main/Cargo.toml)
- [Dockerfile](https://github.com/Limen-Neural/brainstem-daemon/blob/main/Dockerfile)
- [docs/ci.md](https://github.com/Limen-Neural/brainstem-daemon/blob/main/docs/ci.md)

</details>



This page provides a high-level overview of the `brainstem-daemon` build system, containerization strategy, CI/CD pipelines, local review gates, and production deployment procedures. The project targets reproducible builds using Rust 1.98.1 and supports both lightweight core execution and feature-rich IPC via ZeroMQ.

For detailed technical references, see the child pages:
- Cargo Manifest, Profiles, and Feature Flags: [Cargo Manifest, Profiles, and Feature Flags](5.1-Cargo-Manifest-Profiles-and-Feature-Flags)
- Docker Build and Containerization: [Docker Build and Containerization](5.2-Docker-Build-and-Containerization)
- CI/CD Pipelines and Code Quality: [CI/CD Pipelines and Code Quality](5.3-CICD-Pipelines-and-Code-Quality)
- Local Review Gate and Contributor Workflow: [Local Review Gate and Contributor Workflow](5.4-Local-Review-Gate-and-Contributor-Workflow)
- systemd Deployment and SELinux: [systemd Deployment and SELinux](5.5-systemd-Deployment-and-SELinux)
- Packaged Release Qualification: [Packaged Release Qualification](5.6-Packaged-Release-Qualification) *(new in `57a3af6`)*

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
    GHA -.->|runs| QUAL[".github/scripts/qualify-package.py"]
```
Sources: [Cargo.toml:1-54](https://github.com/Limen-Neural/brainstem-daemon/blob/main/Cargo.toml#L1-L54), [Dockerfile:1-60](https://github.com/Limen-Neural/brainstem-daemon/blob/main/Dockerfile#L1-L60), [docs/ci.md:1-23](https://github.com/Limen-Neural/brainstem-daemon/blob/main/docs/ci.md?plain=1#L1-L23)

## Cargo Manifest, Profiles, and Feature Flags

The project relies on `Cargo.toml` to manage metadata, minimum supported Rust version (MSRV) pinning, and optional features. The MSRV is strictly pinned to `1.98.1` across `Cargo.toml`, `rust-toolchain.toml`, and CI configurations [Cargo.toml:1-7](https://github.com/Limen-Neural/brainstem-daemon/blob/main/Cargo.toml#L1-L7). 

Key aspects covered in detail on the child page include:
*   **Dependencies:** Core dependencies such as `neuromod` (0.6.0), `tokio`, `clap`, and `serde`, alongside optional ZeroMQ and `corpus-ipc` dependencies [Cargo.toml:32-46](https://github.com/Limen-Neural/brainstem-daemon/blob/main/Cargo.toml#L32-L46).
*   **Build Profiles:** Customized profiles (`dev`, `release`, `release-with-debug`, `test`, `bench`) tailored for inference performance, arithmetic safety, and profiling [Cargo.toml:60-98](https://github.com/Limen-Neural/brainstem-daemon/blob/main/Cargo.toml#L60-L98).

For details, see [Cargo Manifest, Profiles, and Feature Flags](5.1-Cargo-Manifest-Profiles-and-Feature-Flags).

Sources: [Cargo.toml:1-98](https://github.com/Limen-Neural/brainstem-daemon/blob/main/Cargo.toml#L1-L98)

## Docker Build and Containerization

Containerization is managed via a multi-stage `Dockerfile` based on `rust:1.98.1-bookworm` [Dockerfile:1-10](https://github.com/Limen-Neural/brainstem-daemon/blob/main/Dockerfile#L1-L10). The build setup separates lightweight core builds from full ZeroMQ-enabled builds.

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
Sources: [Dockerfile:1-60](https://github.com/Limen-Neural/brainstem-daemon/blob/main/Dockerfile#L1-L60)

*   **Caching and Security:** Dependencies are fetched prior to source copying to maximize layer caching [Dockerfile:20-26](https://github.com/Limen-Neural/brainstem-daemon/blob/main/Dockerfile#L20-L26). The production image executes under a non-root user (`appuser`, UID 10001) [Dockerfile:47-58](https://github.com/Limen-Neural/brainstem-daemon/blob/main/Dockerfile#L47-L58).

For details, see [Docker Build and Containerization](5.2-Docker-Build-and-Containerization).

Sources: [Dockerfile:1-60](https://github.com/Limen-Neural/brainstem-daemon/blob/main/Dockerfile#L1-L60)

## CI/CD Pipelines and Code Quality

GitHub Actions (`.github/workflows/ci.yml`) has **four jobs**: `rustfmt`, the `stub` matrix (Linux, macOS, Windows), `corpus-ipc` (Linux, `--all-features`), and `packaged release (ubuntu)`, which qualifies the `.crate` archive [docs/ci.md:1-23](https://github.com/Limen-Neural/brainstem-daemon/blob/main/docs/ci.md?plain=1#L1-L23).

*   **Checks:** Linting uses `cargo clippy` with a `-D warnings` policy, alongside formatting validations via `cargo fmt --check` [docs/ci.md:11-17](https://github.com/Limen-Neural/brainstem-daemon/blob/main/docs/ci.md?plain=1#L11-L17) [Dockerfile:34-36](https://github.com/Limen-Neural/brainstem-daemon/blob/main/Dockerfile#L34-L36).
*   **Static Analysis:** `.codacy.yml` and `.deepsource.toml` are in the repo. The Qodana workflow was removed in 0.3.0 ([CHANGELOG.md:126-130](https://github.com/Limen-Neural/brainstem-daemon/blob/main/CHANGELOG.md?plain=1#L126-L130)).

For details, see [CI/CD Pipelines and Code Quality](5.3-CICD-Pipelines-and-Code-Quality).

Sources: [docs/ci.md:1-41](https://github.com/Limen-Neural/brainstem-daemon/blob/main/docs/ci.md?plain=1#L1-L41)

## Local Review Gate and Contributor Workflow

Before submitting changes, contributors must execute a mandatory set of validation commands outlined in `REVIEW.md` and `AGENTS.md`. 

*   **Review Gates:** Includes strict verification of MSRV synchronization across files, execution of stub and corpus-ipc test matrices, and diff hygiene checks [docs/ci.md:36-41](https://github.com/Limen-Neural/brainstem-daemon/blob/main/docs/ci.md?plain=1#L36-L41).

For details, see [Local Review Gate and Contributor Workflow](5.4-Local-Review-Gate-and-Contributor-Workflow).

Sources: [docs/ci.md:36-41](https://github.com/Limen-Neural/brainstem-daemon/blob/main/docs/ci.md?plain=1#L36-L41)

## systemd Deployment and SELinux

Production deployments target Linux environments (such as Fedora-based systems) where `brainstem-daemon` runs as a `systemd` user service.

*   **Security & Networking:** With `corpus-ipc`, the README's SELinux steps label the spine ports (`5555`/`5556`). Since #74 the PUB socket binds loopback (`spine_pub_bind_host = "127.0.0.1"`) unless configured otherwise. The README steps also cover policies to permit socket binding and file access within standard configuration directories (`~/.config/soma/`).

For details, see [systemd Deployment and SELinux](5.5-systemd-Deployment-and-SELinux).

Sources: [Cargo.toml:1-54](https://github.com/Limen-Neural/brainstem-daemon/blob/main/Cargo.toml#L1-L54)

## Packaged Release Qualification

`57a3af6` added a CI gate that tests the **shipped archive** rather than the checkout. `cargo package --list` / `package --locked`, extract, build/test/rustdoc in stub and `corpus-ipc` modes, isolated `cargo install` with CLI and SIGINT/SIGTERM smoke, an external consumer crate, and `cargo publish --dry-run --locked`. Evidence is uploaded as `package-qualification-<sha>` for 90 days.

For details, see [Packaged Release Qualification](5.6-Packaged-Release-Qualification).

Sources: [.github/scripts/qualify-package.py](https://github.com/Limen-Neural/brainstem-daemon/blob/main/.github/scripts/qualify-package.py), [docs/ci.md:43-88](https://github.com/Limen-Neural/brainstem-daemon/blob/main/docs/ci.md?plain=1#L43-L88)
