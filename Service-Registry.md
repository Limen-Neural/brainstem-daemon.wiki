# Service Registry

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Config-driven map of **logical** service names the daemon may interact with. It does not spawn processes or open sockets by itself — it records which named services are enabled for this instance.

## Types

```rust
pub struct ServiceConfig {
    pub name: String,
    pub enabled: bool, // default true when deserializing omitted field
}

pub struct ServiceRegistry { /* HashMap<String, ServiceConfig> */ }
```

## Construction Rules (`from_configs`)

Entries processed **in order**:

1. `enabled: true` → insert/replace (last enabled wins for duplicates).
2. `enabled: false` → **remove** any prior registration for that name.

So a later disable can revoke an earlier enable.

## API

| Method | Behavior |
|--------|----------|
| `new()` | Empty registry |
| `from_configs(Vec<ServiceConfig>)` | Build with rules above |
| `get(name)` | `Option<&ServiceConfig>` |
| `contains(name)` | registered and present |
| `iter()` | values iterator |
| `len()` / `is_empty()` | size helpers |

## Defaults and Policy

- README examples use names like `telemetry` and `critic-ipc`.
- Trading/mining-specific adapters are **intentionally excluded** from default configs.
- Disabled entries such as `mining-adapter` must not appear in the registry after load.

## Access from Daemon

```rust
let daemon = BrainstemDaemon::try_new(cfg)?;
let reg = daemon.registry();
assert!(reg.contains("telemetry"));
```

Services list is taken out of `DaemonConfig` at construction (`mem::take`) into the registry.

---

*Last updated: July 28, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `8176c58` (main)*
