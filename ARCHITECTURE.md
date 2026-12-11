# Architecture

`tix-web` (`github.com/zakotixera/tix-web`) is the TypeScript web frontend for the **Tix** SaaS platform and operator administration portal. It interacts exclusively with `tix-server`'s control plane (`tix-control`, or `tix-allinone`) over `tix-shared/protocol` REST and duplex WebSocket contracts — never directly with `tix-worker` nodes.

> For the broader multi-repository topology and cross-repo governance, see `tix-docs` (`docs/architecture/repository-family.md`).

---

## Core Design Principles

- **Strict Protocol-Only Boundary:** `tix-web` has zero Go module dependencies and never calls `tix-worker` nodes or external target platforms directly. Every command, query, and real-time event flows through `tix-control` using `tix-shared/protocol` `Envelope[T]` and `Frame` contracts.
- **OpenAPI-Driven Typed Client:** Request/response types and error envelopes (`errx` codes) are generated from `tix-server/api/openapi/`, preventing manual DTO drift between backend and frontend.
- **Permission-Aware Surface Separation:** Tenant workspace views (tasks, accounts, notifications, orders) and platform operator views (cluster topology, node draining, audit chain verification, feature flags, kill-switches) are cleanly partitioned and gated by `domain/tenant` RBAC permissions.
- **Zero-Secret Browser Storage:** Never persists raw platform account credentials or private signing keys in browser storage; relies on short-lived `authx` access tokens/secure cookies and surfaces masked PII + zero-custody cashier handoffs only.
- **Composable Package Structure:** Keeps the protocol SDK, real-time state store, and design-system components decoupled from browser routing so they can optionally be reused inside `tix-desktop` WebView builds (`mygo.Bind()`).

---

## Frontend Architecture

```mermaid
flowchart TD
    subgraph BROWSER["tix-web (TypeScript SPA / Workspace)"]
        subgraph SURFACES["Feature Surfaces"]
            TENANT_UI["Tenant Console (Tasks, Accounts, Orders, Notify, Logs)"]
            ADMIN_UI["Operator Console (Cluster Nodes, Quotas, Audit, KillSwitch)"]
            MODAL_UI["Real-Time Modals (Interactive Challenges & Cashier Alerts)"]
        end

        subgraph CORE["Client Core Packages"]
            STATE["Reactive Store & Query Cache"]
            WS["Duplex WS Stream Manager (protocol.Frame + Reconnect)"]
            API["Generated OpenAPI Client (protocol.Envelope[T])"]
            UIKIT["Shared UI Design System"]
        end
    end

    SERVER["tix-control (Control Plane from tix-server)"]

    TENANT_UI --> STATE
    ADMIN_UI --> STATE
    MODAL_UI --> STATE
    TENANT_UI --> UIKIT
    ADMIN_UI --> UIKIT
    MODAL_UI --> UIKIT

    STATE --> API
    STATE <--> WS
    API -->|"HTTPS REST"| SERVER
    WS <-->|"WSS Duplex Frames"| SERVER
```

---

## Planned Repository Layout

```text
tix-web/
├── packages/
│   ├── protocol-client/ # OpenAPI-generated REST client & typed duplex WebSocket client
│   └── ui/              # Reusable design-system primitives, log viewer, challenge & cashier components
├── src/
│   ├── app/             # Router, auth guard, tenant/workspace context & layout shells
│   ├── features/
│   │   ├── auth/        # Login, session lifecycle & API key management
│   │   ├── tasks/       # Task builder, schedule view, live state machine & streaming logs
│   │   ├── accounts/    # Platform account status, QR login flow & masked buyer/address lists
│   │   ├── orders/      # Order history & zero-custody cashier handoff modal
│   │   ├── notify/      # Multi-channel notification rule & routing editor
│   │   ├── cluster/     # Node health, placement metrics, active leases & drain controls
│   │   ├── tenant/      # Workspace members, RBAC roles, plan & quota gauges
│   │   └── ops/         # Hash-chained audit explorer, feature flags & KillSwitch controls
│   └── stores/          # Real-time delta reconciliation from WebSocket frames
└── deploy/              # Production static build & reverse-proxy config hints (packaged via tix-deploy)
```

---

## Real-Time Streaming & Error Handling

1. **Snapshot + Delta Reconciliation:** On workspace load (or WebSocket reconnect), `tix-web` fetches baseline state via REST (`protocol.Envelope[T]`) and applies ordered real-time `protocol.Frame` deltas (task updates, node heartbeats, active challenges, order lock alerts, bounded log lines).
2. **Structured Error UX:** Maps `tix-shared/errx` codes directly to actionable UI states (for example quota admission errors, lease/node offline notices, or retryable transient failures) without leaking internal server stack traces.
3. **Interactive Verification & Cashier Priority:** Incoming challenge prompts and order-locked cashier alerts bypass background view throttling and surface immediately with clear expiration countdowns.

---

## Architectural Invariants

1. **No Direct Upstream Calls:** All external platform interactions occur exclusively inside `tix-worker` / `tix-allinone` (from `tix-server`) or `tix-desktop` (via the shared `tix-engine` library) — never from browser JavaScript.
2. **Contract Sync in CI:** OpenAPI schema generation checks fail CI if `tix-web` types diverge from the pinned `tix-server` OpenAPI contract.
3. **Static Asset Delivery:** Builds to deterministic static assets served behind TLS/CSP headers configured in `tix-deploy`.
