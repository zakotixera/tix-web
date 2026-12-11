# tix-web

**English** | [简体中文](README.zh-CN.md)

Browser-based SaaS dashboard and administration console for the **Tix** ecosystem.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the frontend layering, protocol contract with `tix-server`, real-time streaming architecture, and UI sharing strategy.

## Overview

`tix-web` (`github.com/zakotixera/tix-web`) provides zero-install web access to the control plane (`tix-control`, or `tix-allinone`) of **`tix-server`** for both SaaS tenants and platform operators:

- **Tenant Workspace Console:** Account/session management, task creation & scheduling, live execution log viewer, interactive verification prompts, instant order/cashier handoff views, and notification channel routing.
- **Cluster & Admin Portal:** Multi-tenant workspace RBAC, plan entitlements & quota visibility, live node topology (`shared_worker`, `dedicated_worker`, `client_edge`), tamper-evident audit chain explorer, feature flag rollouts, and emergency platform kill-switches.

## Architecture Highlights

- **Strict Protocol-Only Boundary:** Communicates exclusively with `tix-control` over versioned `tix-shared/protocol` REST (`Envelope[T]`, pagination) and duplex WebSocket (`Frame`) contracts — never directly with `tix-worker` nodes or upstream third-party APIs, and with zero Go runtime coupling.
- **Schema-Driven Type Safety:** Generates typed API models and client hooks directly from `tix-server/api/openapi/` so backend contract changes are caught at build/CI time.
- **Real-Time Duplex State Sync:** Reconciles incremental WebSocket `Frame` deltas (task transitions, node metrics, verification challenges, order locks, live logs) with resilient reconnect and backoff handling.
- **Optional Desktop UI Sharing:** Structured so reusable UI views and protocol clients can be shared cleanly if `tix-desktop` embeds a `MyGo` WebView frontend.

## Status

> Repository initialized. Frontend architectural boundaries and protocol contracts are defined in [ARCHITECTURE.md](ARCHITECTURE.md); TypeScript workspace scaffolding and UI implementation will follow.

## Related Repositories

- `tix-server` — Server repository providing the `tix-control` API (`api/openapi/`) and duplex WebSocket gateway consumed by `tix-web`.
- `tix-shared` — Canonical wire contract definitions (`protocol.Envelope`, `protocol.Frame`, `errx`, `domain/*`).
- `tix-desktop` — Cross-platform desktop client (optional consumer of shared frontend packages).
- `tix-deploy` — Static asset packaging, reverse-proxy/TLS ingress, and container deployment manifests.
- `tix-docs` — Org-wide architecture blueprints (`docs/architecture/repository-family.md`).

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
