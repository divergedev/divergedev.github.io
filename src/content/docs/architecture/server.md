---
title: Server Architecture
description: Architecture overview of the Diverge ConnectRPC Server
---

The Diverge ConnectRPC Server provides a robust API foundation for interacting with Diverge, abstracting away direct Kubernetes API access while maintaining a secure and stateless design.

## Stateless Facade Pattern

The Diverge Server is designed as a **stateless facade**. It does not have its own database or local storage. Instead, the Kubernetes Custom Resource Definitions (CRDs)—`Environment`, `PreviewGroup`, and `AgentTask`—serve as the absolute single source of truth. The server simply translates ConnectRPC requests into Kubernetes API calls on behalf of the authenticated user or sandbox capability token.

## ConnectRPC Services & HTTP Endpoints

The server listens on `:8443` (ConnectRPC / HTTPS / `kubernetes.io/h2c` / Web Dashboard), `:8080` (`http-compat` in-cluster HTTP endpoint for `DIVERGE_MCP_URL` and `DIVERGE_METER_URL`), `:8081` (opt-in `diverge-tunnel-proxy` Service for reverse tunnel HTTP/2 forwarding and `PreviewResolverService`), and `:9090` (`/healthz`, `/readyz`, `/metrics`), exposing:

- **Environment Service (`EnvironmentService`)**: Manages the lifecycle of individual `Environment` resources (create, list, get, update, delete, extend TTL, list/retry hooks).
- **PreviewGroup Service (`PreviewGroupService`)**: Manages single-MR and composed multi-MR `PreviewGroup` resources across namespaces, enforcing per-service-namespace Kubernetes `SubjectAccessReview` authorization (preventing cross-namespace TTL/member spoofing and Macaroon escape) and `If-Match` optimistic concurrency on `DeletePreviewGroup`.
- **Tunnel Service (`TunnelService`)**: Terminates bidirectional Go stdlib HTTP/2 (`h2c`) reverse tunnels over ConnectRPC `raw_data` (`Protocol v3`, backwards-compatible with `Protocol v2`) keyed by `(namespace, preview_id, service)` with per-machine `client_instance_id` reconnect fencing, elevated cross-user `--force` RBAC (`update` + `delete` `environments`), `--shared-preview-owners` CI hybrid attachment, `SIGTERM` tunnel draining (`CLOSE_CODE_SERVER_SHUTDOWN`), and per-namespace SAR-checked `ListTunnels`.
- **Preview Resolver Service (`PreviewResolverService`)**: Served on `:8081` (ConnectRPC HTTP/2 POST & `NO_SIDE_EFFECTS` GET, binary Protobuf or JSON), unifying active local tunnels (tunnel-wins precedence) and ready `Environment` previews from the informer cache, optionally guarded by `--tunnel-proxy-auth-token` (`X-Diverge-Proxy-Token`). External Go BFFs and API gateways can import the standalone zero-Kubernetes `github.com/divergedev/diverge/api/gen` Go module without pulling `k8s.io/*` or `controller-runtime`.
- **AgentTask Service (`AgentTaskService`)**: Manages autonomous `AgentTask` sandboxes (create, get, list, delete, pause, resume with budget bumps, live steering guidance, and pod log streaming).
- **Cluster Service (`ClusterService`)**: Provides cluster-level metadata, topology graphs, and health information.
- **Auth Service (`AuthService`)**: Handles authentication verification, `/auth/config` PKCE discovery (`--oidc-cli-client-id`), OIDC browser login (`/auth/login`, `/auth/callback`), and identity endpoints.
- **Remote MCP Endpoint (`POST /mcp`)**: Serves Model Context Protocol (MCP) JSON-RPC tools over HTTP for IDE and in-cluster agent integrations.
- **AgentTask Metering Endpoint (`POST /api/v1/agenttask/meter`)**: Receives idempotent (`requestId` deduplicated via `status.lastMeterRequestIds`) LLM `tokensUsed`, `costUSD`, and `iteration` heartbeats from autonomous `AgentTask` sandboxes, returns live human steering `guidance` and `previewUrl`, enforces Macaroon `allowed_models` (including prefix wildcards like `claude-*`), checks cumulative `status.costUSD` and `status.tokensConsumed` against the effective budget (where a positive `spec.budgetUSD` or `spec.budgetTokens` replaces the Macaroon's `max_cost_usd` or `max_tokens` caveat, and the caveat serves as a fallback only when the `spec` field is unset or zero) as well as `iteration` against `spec.maxIterations`, and auto-pauses tasks (`429 Too Many Requests`) when limits are exceeded.

## Streaming Capabilities

The server leverages ConnectRPC's streaming capabilities to provide real-time updates without polling:

- **Watch Events**: Clients can subscribe to a stream of CRD changes (e.g., watching an Environment's status transition from `Pending` to `Ready`).
- **Log Streaming**: The server can stream application logs from preview environment pods directly to the CLI or UI.

## Auth Chain

Security is enforced through a composable authentication and authorization chain:

1. **OIDC / K8s TokenReview / Macaroon Capability Auth**:
   - **OIDC & TokenReview**: Verifies human JWTs against the configured OIDC provider (supporting dual audiences across web `clientId` and Direct PKCE `--oidc-cli-client-id`) or ServiceAccount tokens via the Kubernetes `TokenReview` API. Prefixed OIDC identities (`--oidc-username-prefix` and `--oidc-groups-prefix`, defaulting to `"oidc:"`, blocking raw `system:` and `divergedev:` claims) ensure OIDC tokens cannot escalate into cluster-reserved subjects.
   - **Macaroon Capability Tokens**: Verifies HMAC-SHA256 chained Macaroons presented by `AgentTask` sandbox pods against `DIVERGE_MACAROON_ROOT_KEY`, the namespace-scoped `diverge-agenttask-tokens` index `Secret`, and live `AgentTask` state (`Active` and not suspended). Both `diverge_token` session cookies and Macaroon tokens are explicitly rejected on `TunnelService/Tunnel`.
2. **Identity & Caveat Extraction**: User/group identity or Macaroon caveats (`task_id`, `namespace`, `repo`, `branch`, `tools`, `models`, `max_cost_usd`, `max_tokens`, `expires`) are extracted from the validated token.
3. **RBAC (`SubjectAccessReview`) & Caveat Enforcement**: Before performing any action (and every 5 minutes during active reverse tunnels, closing with `CLOSE_CODE_AUTH_EXPIRED` on expiry or revocation), the server uses the Kubernetes `SubjectAccessReview` API (or Macaroon namespace/tool/budget caveat verification) to ensure the caller is authorized on the target resource in the specified namespace.

## Deployment Topology

When the server is enabled, the typical Diverge deployment topology expands:

- **Controller**: The core operator managing `Environment`, `PreviewGroup`, and `AgentTask` CRDs, minting Macaroons, and orchestrating cleanups.
- **Proxy & Activator**: The layer-7 routers handling header/subdomain routing and cold-start wake-up (`--wake-splash`).
- **Server**: The user-facing ConnectRPC API facade, embedded React Web Dashboard, `/mcp` server, and `AgentTask` metering endpoint.

This separation of concerns ensures that the data plane (Proxy), control plane (Controller), and management API (Server) scale independently.
