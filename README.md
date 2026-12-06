# U-Connect Companion Releases

Official public plugin distribution repository for **U-Connect Companion** (Unraid 6.12+).

## Install on Unraid

1. Open Unraid WebGUI → **Plugins** → **Install Plugin**
2. Paste the plugin URL and click **Install**:

```text
https://github.com/gzsll/u-connect-companion-releases/releases/latest/download/UConnectCompanion.plg
```

## Phase 1 Features

- **Same-origin GraphQL endpoint**: Proxied at `/uconnect-companion/graphql` via Unraid Nginx (supports HTTP and `graphql-transport-ws` subscriptions) while binding locally to `127.0.0.1:9475`.
- **Zero-config authentication**: Reuses existing Unraid API keys and role/resource permissions.
- **Capability discovery**: `Query.capabilities` exposes plugin version and active feature flags (`network.metrics`, `host.metrics`, `server.power.*`) for graceful client fallback.
- **Real-time network & host metrics**: Per-interface throughput (`rxBytesPerSec` / `txBytesPerSec`), system load averages, CPU frequency, and memory breakdown (ZFS ARC, Docker, VM, System).
- **Power management**: Admin-restricted `shutdown`, `reboot`, and optional `sleep` actions with audit logging.

## Issues & Feedback

Please open bug reports or feature requests in [Issues](https://github.com/gzsll/u-connect-companion-releases/issues).
