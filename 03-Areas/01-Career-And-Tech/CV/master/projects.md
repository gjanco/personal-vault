---
tracks:
  - senior-staff-ic
  - engineering-manager
last_updated: 2026-12-18
---

### Homelab Kubernetes & Observability Platform (`home-k8s`)
- **Status / Dates:** Active (`2026`, ongoing)
- **Export For:** `senior-staff-ic` *(for `engineering-manager`, omit by default or summarize briefly if domain-relevant to observability/platform roles)*
- **Link:** `https://github.com/gjanco/home-k8s` *(don't export, this is a private repo)*
- **Tech:** `Talos Linux`, `Kubernetes (1.37.1)`, `Argo CD`, `Helm`, `Kustomize`, `MetalLB`, `Longhorn`, `1Password Connect`, `OpenTelemetry`, `Gatus`, `Docker Compose`, `PostgreSQL (VectorChord)`, `Valkey`, `Caddy`, `Bash / jq`, `Cloudflare / UniFi DDNS`
- **Problem / Goal:** Build a reproducible, bare-metal Kubernetes and self-hosted services platform for hands-on DevOps/Kubernetes practice, real household workloads (photos, budgeting, status page), and end-to-end observability pipeline testing (including Mezmo telemetry validation).
- **Architecture & Trade-offs:**
  - **Immutable bare-metal K8s (`Talos Linux v1.14.7`):** Custom Image Factory schematic (`iscsi-tools`, `util-linux-tools`) for Longhorn, declarative config generation (`gen-config.sh`) pulling `talos-secrets.yaml` directly from 1Password so cluster credentials stay out of Git.
  - **etcd quorum decision:** Converted `talos02` from a second control plane to a worker (2026-12-07) because a 2-member etcd cluster loses quorum if *either* node fails; running 1 control plane (`talos01`) + 1 worker keeps the API available if the worker goes down, paired with documented single-member etcd snapshot/restore runbooks.
  - **GitOps & secrets management:** Deployed Argo CD (`v3.6.4`) with `selfHeal` reconciling Helm + Kustomize apps from `main`, backed by 1Password Connect Operator (`sync-wave: -1`, `OnePasswordItem` CRDs) and documented credential-rotation procedures.
  - **Networking, storage & ingress:** MetalLB layer-2 LoadBalancer IP pool with pinned Service IPs; Longhorn 2-replica block storage over Talos `UserVolumeConfig` (`/var/mnt/longhorn`); UniFi DDNS + Cloudflare DNS + Caddy TLS reverse proxy (public endpoints plus private-IP-restricted LAN-only internal services).
  - **Multi-tier OpenTelemetry pipelines:** In-cluster OTel Collector DaemonSet (`logs`, kubelet `metrics`, K8s `events` → Mezmo); Docker Compose OTel Collector using `fluentforward` with `fluentd-async: "true"` (replaced root bind-mounted `/var/lib/docker/containers` scraping to drop `user: "0:0"` host access and avoid blocking app startup) plus PostgreSQL (`pg_monitor`), Valkey, and Immich Prometheus metric scraping → Mezmo and Datadog (metrics); native Windows OTel Collector service for Windows Event Logs, syslog, and Caddy logs.
  - **Prior experiments:** Evaluated NFS over WSL2, SMB CSI storage, K8s PostgreSQL with nightly backup CronJob, Grafana/Loki/Tempo/Prometheus stack, Datadog Agent, and Kata Containers.
- **Outcome / Proof:**
  - Built a custom **Gatus** status page (`status.jancofamily.com`, with Caddy blocking the external push endpoint with `403` and internal host/error details hidden) fed by a read-only RBAC `k8s-checks` CronJob (`kubectl` + `jq` + `curl`) checking node readiness, Deployments, DaemonSets, `OnePasswordItem` sync, and MetalLB IP drift every 2 minutes with Gmail SMTP alerts.
  - Documented rebuild, add-node, upgrade, secret-rotation, and troubleshooting runbooks (Talos 1.14 PodSecurity `baseline` vs. `privileged`, deprecated `allowSchedulingOnControlPlanes` / `kubelet.extraMounts` migrations, Flannel subnet route loss breaking MetalLB validating webhook on node rejoin).
- **Skill Evidence (Do Not Export):** Reinforces `Kubernetes`, `OpenTelemetry`, `PostgreSQL`, `Git / GitHub / CI-CD`, and adds hands-on evidence for `Talos Linux`, `Argo CD`, `Helm`, `Kustomize`, `MetalLB`, `Longhorn`, `1Password Connect`, `Docker Compose`, and `Caddy`.
- **Role-Track Framing (Do Not Export):**
  - *Senior / Staff IC:* Concrete proof of current hands-on Kubernetes platform engineering, least-privilege security choices, observability architecture, failure-mode reasoning, and operational runbooks.
  - *Engineering Manager:* Keep off standard 1–2 page EM resumes unless targeting observability/platform engineering orgs; useful as a brief interview talking point showing sustained hands-on curiosity and security/runbook rigor.
