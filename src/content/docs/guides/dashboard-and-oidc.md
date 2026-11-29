---
title: Web Dashboard & OIDC SSO
description: Enable the embedded React Web Dashboard and configure OIDC Single Sign-On (Okta, Google Workspace, Dex, Keycloak, Zitadel) on diverge-server.
---

`diverge-server` includes an embedded single-page Web Dashboard (`web/`) built with React and ConnectRPC that visualizes active `PreviewGroup`s, child `Environment`s, autonomous `AgentTask` sandboxes, database migration hooks, live pod logs, and service topology graphs.

---

## 1. Enabling the Web Dashboard

Enable both `server.enabled` and `server.dashboard.enabled` in your Helm values:

```yaml
# values-production.yaml
server:
  enabled: true
  replicaCount: 2
  dashboard:
    enabled: true
  cors:
    allowedOrigins: "https://diverge.example.com"
```

Install or upgrade the release from the root of your `diverge` repository checkout:

```bash
# Run from the root of the diverge repository checkout
kubectl apply -f charts/diverge/crds/
helm upgrade --install diverge charts/diverge \
  -n diverge-system --create-namespace \
  -f values-production.yaml
```

---

## 2. Authentication Modes

`diverge-server` supports a composable authentication chain:

1. **OIDC Browser Login + JWT Bearer Auth** (`--oidc-issuer-url`) — For human users via Okta, Google Workspace, GitHub/Dex, Zitadel, or Keycloak.
2. **Kubernetes `TokenReview` Auth** (always enabled) — For CI runners and `kubectl` ServiceAccount tokens.
3. **Macaroon Capability Auth** (`DIVERGE_MACAROON_ROOT_KEY`) — For sandboxed `AgentTask` pods calling back into `diverge-server` (`/mcp` and `/api/v1/agenttask/meter`).

---

## 3. Configuring OIDC (Okta / Google / Dex / Keycloak)

1. Create a Secret containing your OIDC client secret alongside an independently generated base64 session signing key (`session-secret`) and a `:8081` tunnel-proxy bearer token (`tunnel-proxy-token`):

```bash
kubectl create secret generic diverge-oidc-client \
  -n diverge-system \
  --from-literal=client-secret="YOUR_OIDC_CLIENT_SECRET" \
  --from-literal=session-secret="$(openssl rand -base64 32)" \
  --from-literal=tunnel-proxy-token="$(openssl rand -hex 32)"
```

2. Configure `server.auth` in Helm (matching `charts/diverge/values.yaml`):

```yaml
server:
  enabled: true
  # Reverse tunnels & opt-in :8081 tunnelProxy require single-replica server state.
  replicaCount: 1
  dashboard:
    enabled: true
  cors:
    allowedOrigins: "https://diverge.example.com"
  auth:
    audiences:
      - diverge-api
    secureCookies: true
    session:
      secretRef:
        name: diverge-oidc-client
        key: session-secret
    oidc:
      enabled: true
      issuerUrl: https://sso.example.com/oauth2/default
      clientId: diverge-web
      cliClientId: diverge-cli-pkce
      redirectUrl: https://diverge.example.com/auth/callback
      usernamePrefix: "oidc:"
      groupsPrefix: "oidc:"
      allowedGroups: "platform-engineering,developers"
      clientSecretSecretRef:
        name: diverge-oidc-client
        key: client-secret
  rbac:
    targetNamespaces:
      - diverge-previews
    oidcTunnelGroups:
      - developers
  tunnelProxy:
    createPerTunnelServices: false
    authTokenSecretRef:
      name: diverge-oidc-client
      key: tunnel-proxy-token
    service:
      enabled: true
      port: 8081
```

### Security Highlights

- **CSRF State, `SameSite=Lax` & Sanitized Redirects**: `/auth/login` generates a cryptographic random state stored in an `HttpOnly`, `SameSite=Lax` cookie and sanitizes `return_url` to prevent open redirects.
- **Direct IdP PKCE CLI Login (`cliClientId`)**: `diverge login` discovers `cliClientId` from `/auth/config`, runs an RFC 8252 loopback PKCE flow (`http://127.0.0.1/auth/callback`), and exchanges tokens directly with your IdP without cluster kubeconfigs.
- **Group Enforcement & Prefixed OIDC RBAC**: When `allowedGroups` is configured, `/auth/callback` verifies group membership before issuing `diverge_token`. `usernamePrefix` and `groupsPrefix` (default `"oidc:"`) prevent OIDC claims from colliding with `system:` or `divergedev:` Kubernetes subjects, while `server.rbac.oidcTunnelGroups` binds tunnel `create`/`get`/`list` RBAC cleanly per namespace.
- **Protected `:8081` Tunnel Proxy (`X-Diverge-Proxy-Token`)**: Setting `server.tunnelProxy.authTokenSecretRef` requires proxy callers (such as ingress proxies or BFFs) to send that exact `tunnel-proxy-token` secret value in the `X-Diverge-Proxy-Token` header for both reverse-tunnel HTTP forwarding and `PreviewResolverService.ResolvePreview`.
- **Namespace-Scoped Authorization**: Human and `ServiceAccount` principals are checked with Kubernetes RBAC / `SubjectAccessReview` (re-checked every 5 minutes on active tunnels); Macaroon callers are checked against their caveats and rejected on `TunnelService/Tunnel`.

---

## 4. Interactive Dashboard Features

- **Environment Creation, Target Cluster Placement & Live Feature Flag Overrides (`FlagsTab`)**:
  - Create preview `Environment`s targeting either `local` or a federated spoke cluster (`spec.deploy.clusterRef` + same-namespace kubeconfig `Secret`), inspect resolved target clusters across the Environments list and **Environment Detail** overview, and add, toggle (`true` / `false`), or remove feature flag overrides (`spec.features.overrides`) directly from the **Flags** tab using partial `UpdateMask` (`spec.features.overrides`) updates alongside one-click TTL extension and hook job retries.
- **Interactive Verification & Contract Replay (`VerifyReplayTab`)**:
  - Run `doctor` diagnostics + HTTP readiness/latency SLO checks (`POST /api/v1/environments/verify`) or paste/upload `.jsonl` / `.har` traces for baseline-vs-preview contract diffing (`POST /api/v1/environments/replay`) directly from the **Verify & Replay** tab, with extracted variable badges (`[REDACTED]` for header-derived values), field-level diff tables, and one-click **Auto-Fix (`AgentTask`)** escalation.
- **Multi-Service `PreviewGroup` Composition & Detail**:
  - Compose multi-MR `PreviewGroup`s directly from **Preview Groups → Compose Preview Group** by picking any combination of open PR/MR `Environment`s across namespaces and/or custom/baseline service rows, choosing per-MR database preservation or a shared group database mode (`neon`, `schema`, `cnpg`, `snapshot`, `fresh`, `shared`), handling conflict retries automatically, and generating a shared routing header + `?_diverge_env=` magic preview link.
  - Inspect `Overview` (source branch/PR, copyable routing headers, TTL countdown, group target cluster, joined MR provenance badges `repo#PR · branch`, **Join Services** modal, per-service **Detach** with `If-Match` final-service delete confirmation and source promotion, and direct links to each child `Environment`), interactive `Topology` graph, Kubernetes `Conditions`, and live `YAML`.
- **Autonomous `AgentTask` Steering & Linked Previews**:
  - Send live steering guidance, pause/resume execution with optional USD budget bumps, stream sandbox pod logs, and jump directly to the task's **Linked Preview Environment** (`agent-preview-<task>`) and external preview URL.
- **FinOps Cost & Usage Analytics (`/analytics` and `/usage`)**:
  - Inspect fleet hourly burn, monthly run-rate, cumulative accrued spend, active service-hours, `AgentTask` LLM spend, scale-to-zero hibernation savings, and `PreviewGroup` delta-routing savings via `ClusterService.GetCostSummary`, with inline **OpenCost Live** vs. **Rate-Card Estimate** attribution badges and interactive **7d / 30d daily spend & savings trend charts** backed by the 30-day `diverge-finops-ledger` teardown history.
  - Filter by namespace scope, toggle **Include closed/deleted history** to inspect torn-down PR consumers alongside live previews, monitor per-namespace quota utilization (`max-active-environments`, `max-hourly-cost-usd`, `max-cnpg-clusters`) and custom warning thresholds (`divergedev.com/budget-alert-threshold`), inspect per-service footprints, sort top PR consumers with live TTL and budget warning callouts, and download **1-click CSV or JSON chargeback reports** (`Export CSV` / `Export JSON`).
