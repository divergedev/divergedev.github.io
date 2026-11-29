---
title: Overview
description: Overview of Diverge
---

Diverge is an open-source environment-as-a-service engine for Kubernetes. It allows platform engineers, DevOps, and developers to easily create and manage preview environments.

![Diverge CLI Quickstart Session](/images/terminal-quickstart-demo.svg)

## Who is it for?
- **Platform Engineers & DevOps:** Eliminate duplicate staging clusters and reduce cloud costs by 90%+ using shared baselines, scale-to-zero hibernation, and FinOps namespace quotas.
- **Developers:** Get instant delta preview environments for every pull request without waiting for full-stack CI deploys or contested staging slots.
- **AI Engineers & Autonomous Agents:** Run spec-driven coding agents (`AgentTask` / `diverge task`) in isolated `gvisor` / `kata` / `agent-sandbox` pods with attenuated Macaroon capability tokens, automatic linked preview environments, and live LLM cost/token metering.

## Key Concepts

- **Environment CRD:** Declarative Kubernetes resource defining a preview environment.
- **Autonomous Agent Sandboxes (`AgentTask`):** Isolated Kubernetes sandboxes (`gvisor` / `kata` / `agent-sandbox` / `pod`) with attenuated Macaroon capability tokens, automatic linked preview environments (`divergedev.com/preview-enabled: "true"`), and idempotent live LLM token/cost metering (`POST /api/v1/agenttask/meter`).
- **Interactive PR/MR Slash Commands:** Trigger previews, compose multi-MR PreviewGroups, run readiness/replay checks, extend TTLs, steer active agents, or adjust LLM budgets directly from GitHub/GitLab comments (`/diverge preview`, `/diverge group`, `/diverge ungroup`, `/diverge verify`, `/diverge replay`, `/diverge fix`, `/diverge guide`, `/diverge budget`, `/diverge status`, `/diverge extend-ttl`, `/diverge teardown`, `/diverge pause`, `/diverge resume`).
- **Delta Deployments:** Deploy only what has changed instead of an entire microservice stack.
- **Routing Modes:** Uses header-based or subdomain routing to share baseline environments.
- **Security Hardened:** Macaroon capability tokens, finalizer-based teardown, RFC 7230 header validation, path traversal prevention, and constant-time secret comparison.

## Architecture

```text
       [Developer / AI Agent] -- (Git Push / Slash Cmd / MCP) --> [GitHub/GitLab / Server]
                                                                            |
                                                                 (Webhook / ConnectRPC)
                                                                            v
[Traffic] --> (Ingress/Gateway) --> [Diverge Controller] -----> [AgentTask Sandbox]
                     |                     |                     (Macaroon + Metering)
                     +-- (Header match)    +-- (Creates)
                     |                     v
                     v              [PreviewGroup] -> [Environments]
             [Activator Proxy]
                     |
        (Wake Splash & Route)
                     v
             [Preview Deployment] (Delta, scalable to 0)
```

## Comparison

![Traditional Full-Stack Duplication vs. Diverge Delta Preview](/images/delta-vs-duplicated.svg)

| Feature | Diverge | Full Namespace Clone | Signadot | Telepresence |
|---------|---------|----------------------|----------|--------------|
| Speed | Fast (Delta) | Slow | Fast | Fast (Local) |
| Cost | Lowest (Scale-to-Zero) | High | Medium (SaaS) | Medium (SaaS) |
| Open Source | Yes | N/A | No | Partial |

## Quality

Diverge is rigorously tested across packages to ensure robust preview environments, including Property-Based Testing (PBT) using the Hegel framework.

## Recently Shipped

- **Reverse HTTP/2 Tunnels (`Protocol v3`), Kubeconfig-Free `diverge tunnel` & Direct PKCE `diverge login` (`v0.30`)** — Bidirectional Go stdlib HTTP/2 (`h2c`) reverse tunnels over ConnectRPC `raw_data` with RFC 9113 per-stream flow control, unbounded SSE/ConnectRPC streaming, multi-service `(namespace, preview_id, service)` leases with `client_instance_id` reconnect fencing, `UID`/`ResourceVersion` lease release preconditions, and `SIGTERM` draining (`/readyz`); ConnectRPC `PreviewResolverService.ResolvePreview` & `TunnelService.ListTunnels` on opt-in `:8081` `diverge-tunnel-proxy` (`X-Diverge-Proxy-Token` optional); zero-kubeconfig `diverge tunnel` (`--json`, `--wait-ready`, `--meta`, `--token-cmd`), `diverge tunnel list`, and RFC 8252 Direct IdP PKCE `diverge login`; prefixed OIDC SAR identities (`oidc:`); and standalone zero-Kubernetes `github.com/divergedev/diverge/api/gen` Go Protobuf/ConnectRPC submodule
- **Turnkey Multi-MR `PreviewGroup` Composition (`v0.29`)** — Atomic `Join` / `Leave` composition engine (`divergedev.com/group-members`, `divergedev.com/composed: "true"`) with SCM provider + project ownership guards (`--force` takeover), auto-delete on final active MR departure, source-bound standalone PR hibernation, and optional shared group-level databases (CNPG cross-namespace `<svc>.<anchorNS>.svc` DNS rewrite, Neon CoW, durable migration digests); `diverge preview join` / `leave` CLI; `group` / `diverge_group` GitHub Action & GitLab CI component inputs; `/diverge group` / `/diverge ungroup` PR/MR slash commands with automatic push sync & close detach; `diverge_join_preview_group` / `diverge_leave_preview_group` MCP tools; and the Web Dashboard **Compose Preview Group** / **Join Services** / **Detach** workflow
- **Multi-Cluster Federation Phase 2, Neon CoW Postgres Branching & MCP Historical FinOps (`v0.28`)** — `.diverge.yaml` `deploy.cluster_ref` + generated JSON Schemas, CLI/CI `--cluster` & `--cluster-secret` flags (`diverge create`, `diverge preview create`, GitHub Action, GitLab CI component), `ArgoCD` & `ArgoRolloutsDeployer` spoke destination support, `diverge doctor` `DIV-111` spoke reachability diagnostics, Web Dashboard federation UX, the `neon` Copy-on-Write database provider (`DATABASE_URL` + `DATABASE_URL_DIRECT`, falling back to the pooled URI when unpooled lookup fails), and `include_historical` / `window_days` on `diverge_get_cost_summary`
- **Multi-Cluster Preview Federation, Historical FinOps Ledger & Istio Ambient Waypoint E2E (`v0.27`)** — Hub-and-spoke kubeconfig resolution (`spec.deploy.clusterRef` & `PreviewGroup.spec.clusterRef`) with SSRF-hardened HTTPS validation and immutable `status.targetCluster` pinning across `DirectDeployer`, `KEDAHTTPScaledObjectDeployer`, `GatewayRouter`, `IstioRouter`, `CNPGDatabaseProvider`, and `StreamLogs`, durable 30-day teardown cost history (`diverge-finops-ledger`, `diverge cost --history --window-days`, `/analytics` 7d/30d trend charts), and Istio Ambient `ztunnel` + Waypoint L7 GAMMA conformance
- **CLI/MCP Cost Export, Live OpenCost Attribution & Multi-Mesh E2E Conformance (`v0.26`)** — `diverge cost` (`finops`) CLI with `table`/`json`/`yaml`/`csv` exports and `--fail-on-budget-warning`, `diverge_get_cost_summary` MCP tool, OpenCost Allocation API live compute/resource enrichment (`DIVERGE_OPENCOST_URL`), Slack/HTTP budget webhook alerts (`DIVERGE_BUDGET_WEBHOOK_URL`), 1-click CSV/JSON export + live OpenCost/alert-threshold indicators on `/analytics` (`/usage`), and automated Istio, Linkerd, and Cilium Gateway API/GAMMA E2E conformance
- **FinOps Cost Attribution, Hibernation Savings & Usage Analytics (`v0.25`)** — Configurable unit rate cards (`DIVERGE_COST_*`), sleep/wake transition tracking (`divergedev.com/hibernated-at` / `divergedev.com/hibernated-seconds`), `ClusterService.GetCostSummary` with scoped `diverge_get_cost_summary` Macaroon authorization, Prometheus resource/savings/lifetime metrics, and the `/analytics` Web Dashboard
- **Native Helm Notifier Config & Opt-In Organization Webhooks (`v0.24`)** — `notifier.baseUrl`, `notifier.tokenSecretRef`, `extraArgs` / `extraEnv`, per-repo `.diverge.yaml` `image.repository` overrides, and automatic skipping of non-Diverge repositories under `serviceconfig`
- **Stateful Trace Chaining & Listener `h2c` Recording (`v0.23`)** — Per-environment `extract` rules (`$.nested.items[0].id`, `$header.<Name>`, `$status`) and `{{var}}` interpolation in `diverge replay` (`--sequential`) with `[REDACTED]` header-credential masking in reports, automatic CRUD ID chaining (`diverge record --auto-chain`), and listener HTTP/2 cleartext (`h2c`) + upstream trailer forwarding
- **Traffic Recording Proxy, Deep Trace Sanitization & Self-Healing (`v0.22`)** — `diverge record` reverse-proxy recorder, `diverge replay sanitize`, fail-closed query/JSON body field redaction, `--auto-fix` / `--fix` self-healing `AgentTask` dispatch, and the Web Dashboard **Verify & Replay** tab (`POST /api/v1/environments/verify` & `/api/v1/environments/replay`)
- **HAR/Multi-Cookie Replay Hardening & Multi-Service Verification (`v0.21`)** — Browser/Playwright `.har` trace import, host wildcard filtering (`--filter-host`), automatic `diverge_env` sticky-cookie stripping on multi-cookie headers, and per-service `PreviewGroup` verification probes
- **Argo Rollouts Progressive Delivery (`v0.21`)** — Native `argoproj.io/v1alpha1` `Rollout` deployer (`--deploy-provider=argo-rollouts`), automated canary `AnalysisTemplate` verification (`diverge verify` / `diverge replay`), and KEDA `HTTPScaledObject` scale-to-zero targeting for `Rollout` workloads
- **Deterministic Traffic Replay & Contract Diffing (`v0.20`)** — `diverge replay` CLI and `diverge_replay` MCP tool for replaying `.jsonl`, `.har`, and `.json` traces against baseline and preview environments with HTTP/gRPC status parity, p50/p95 latency reporting, per-request latency thresholds, JSON schema diffing, and binary Protobuf wire/descriptor contract diffing
- **Production AgentTask Sandboxes & `diverge task` CLI (`v0.19`)** — `.diverge/agent.yaml` repository config, `diverge task init|create|status|list|logs|guide|pause|resume|delete`, `SandboxSuspender` pod suspension + linked preview hibernation, and idempotent `requestId` LLM metering returning live `guidance` and `previewUrl`
- **Unified CI Verification & Full-Stack Data Isolation (`v0.18`)** — `diverge verify` SLO & baseline parity gate with `$GITHUB_STEP_SUMMARY`, S3/GCS/MinIO object storage prefix isolation, Redis/Valkey keyspace isolation, and topological PostgreSQL FK/view cloning
- **Autonomous Agent Sandboxes (`AgentTask`)** — Isolated coding agent pods with Macaroon capability tokens, automatic linked preview environments (`divergedev.com/preview-enabled: "true"`), and live LLM cost/token metering (`POST /api/v1/agenttask/meter`)
- **Interactive PR/MR Slash Commands** — Manage environments, steer running agents, and bump budgets via `/diverge preview`, `/diverge fix`, `/diverge guide`, `/diverge budget`, `/diverge status`, `/diverge extend-ttl`, `/diverge teardown`, `/diverge pause`, and `/diverge resume`
- **Built-in MCP Server & Web Dashboard** — Both remote HTTP (`/mcp`) and CLI stdio (`diverge mcp`) MCP servers, plus an embedded React Web Dashboard with OIDC SSO
- **Activator Wake-Up Splash Page & Idle Hibernation** — Browser-friendly `202 Accepted` auto-refreshing splash screen (`--wake-splash`) during cold starts, idle hibernation (`divergedev.com/hibernate-after`), and Prometheus preview cost estimation (`diverge_environment_estimated_hourly_cost_usd`)
- **GitLab & GitHub Commit Statuses** — Automated `diverge/preview` merge gating across both GitHub and GitLab
- **Knative & KEDA Scale-to-Zero** — Previews scale to zero and wake automatically on traffic via Activator Proxy
- **SchemaProvider & Ariga Atlas** — Automated `CREATE SCHEMA IF NOT EXISTS` with per-schema roles and declarative/versioned Atlas migrations
- **PreviewGroups** — Higher-level CRD to manage all changed services for a single MR/PR or composed across multiple open PRs/MRs

## Roadmap (Coming Soon)

- **Dynamic multi-cluster placement & spoke FinOps** — Policy/capacity-based spoke selection and multi-cluster OpenCost aggregation
- **Serverless CoW database hibernation sync** — Automatic CoW compute endpoint suspend/wake coordination and dedicated branch rate-cards
