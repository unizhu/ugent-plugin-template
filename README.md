# UGENT Plugin Template

A `cargo generate` template for scaffolding new UGENT channel plugins.

## Quick Start

```bash
# Install cargo-generate if you don't have it
cargo install cargo-generate

# Generate a new channel plugin
cargo generate --git https://github.com/unizhu/ugent-plugin-template
# You'll be prompted for:
#   project-name (e.g., channel-myapp)
#   channel-name (e.g., My App)
```

## What You Get

```
channel-myapp/
├── .github/workflows/ci.yml   # fmt + clippy + test
├── Cargo.toml                  # deps on ugent-plugin-* SDK crates
└── src/
    └── main.rs                 # Full standard lifecycle
```

The generated plugin includes out of the box:

- **Tracing** — structured logging via `worker-common::tracing`
- **TLS** — rustls crypto provider installed automatically
- **Env vars** — `socket_path()`, `plugin_id()`, `heartbeat_secs()`
- **Heartbeat** — periodic health reporting to the bridge
- **Outbound polling** — `outbound_poll_loop` handles dequeue → send → ack/nack
- **Outbox** — crash-recovery file for in-flight outbound messages
- **Graceful shutdown** — SIGINT/SIGTERM handling
- **Connection state** — health tracking for heartbeats
- **CI** — GitHub Actions with fmt, clippy, and test

## What You Need to Implement

1. **Channel API connection** — in the `TODO` section of `run()`
2. **Send function** — the closure passed to `outbound_poll_loop`
3. **Inbound handling** — receive messages from your channel, normalize, and call `ingest_inbound()`
4. **Channel-specific modules** — split your code into `inbound/`, `outbound/`, `media/` as needed

## Configuration

| Env Var | Default | Description |
|---------|---------|-------------|
| `UGENT_PLUGIN_BRIDGE_SOCKET` | `~/.ugent/plugin-bridge.sock` | Bridge IPC socket path |
| `UGENT_PLUGIN_ID` | `default` | Plugin instance ID |
| `UGENT_PLUGIN_HEARTBEAT_SECS` | `30` | Heartbeat interval |
| `UGENT_OUTBOUND_POLL_INTERVAL_MS` | `2000` | Outbound poll interval |
| `UGENT_OUTBOUND_BATCH_SIZE` | `20` | Messages per poll batch |
| `UGENT_MAX_IN_FLIGHT` | `16` | Max concurrent outbound sends |

## Conformance

This template follows [PLUGIN_STANDARD.md](https://github.com/unizhu/ugent/blob/main/ugent-plugin/docs/PLUGIN_STANDARD.md) by default.

## See Also

- [Plugin SDK Guide](https://github.com/unizhu/ugent/blob/main/ugent/docs/PLUGIN_SDK.md)
- [Plugin Standard](https://github.com/unizhu/ugent/blob/main/ugent-plugin/docs/PLUGIN_STANDARD.md)
- [UGENT Architecture](https://github.com/unizhu/ugent/blob/main/ugent/docs/plans/UGENT_ARCHITECTURE.md)
