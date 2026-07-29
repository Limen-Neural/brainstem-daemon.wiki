# Testing

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Commands

```bash
# Full matrix including optional feature
cargo test --all-features

# Core-only (no libzmq required for the feature set)
cargo test --no-default-features
```

## Registry (`registry.rs`)

| Test | Asserts |
|------|---------|
| `empty_registry` | empty / len / contains |
| `from_configs_ignores_disabled` | disabled names absent |
| `lookup_returns_service` | get known/unknown |
| `duplicate_names_last_enabled_wins` | last enable wins |
| `duplicate_enabled_then_disabled_is_removed` | disable revokes |

## Daemon (`daemon.rs`)

| Test | Asserts |
|------|---------|
| `daemon_builds_registry_from_config` | services loaded |
| `daemon_ignores_disabled_services` | mining-adapter disabled |
| `decode_inputs_*` | fill, modulators, zero-pad + defaults |
| `daemon_allows_u16_max_total_neurons` | boundary OK |
| `daemon_rejects_total_neurons_above_u16_max` | clear error text |
| `daemon_rejects_neuron_count_usize_overflow` | overflow message |
| `stub_backend_basic_tick` | one emit into `CollectingSpikeSink` |

## Backend Coverage

- Stub path is always testable under `--no-default-features`.
- ZMQ types compile under `--features corpus-ipc` / `--all-features` (CI installs libzmq).

## Related

- [CI and Quality](CI-and-Quality)
- [Backend I/O](Backend-IO)

---

*Last updated: July 28, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `8176c58` (main)*
