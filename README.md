# biggs.dog

> Biggs was my dog. He was the best boy and when I found out I could buy a domain with .dog as the extension, I migrated my homelab services to biggs.dog to honor him.

## Overview

This is a mono repository for home infrastructure and Kubernetes clusters, following Infrastructure as Code (IaC) and GitOps practices using [Flux](https://fluxcd.io/). Desired state lives in Git; Flux reconciles it into the clusters.

The homelab is split across **two clusters**:

- **`cluster0`** - an on-prem single-node [Talos Linux](https://www.talos.dev/) management cluster (LAN IP `192.168.2.31`) acting as the **management plane**: the Talos management plane ([Omni](https://omni.siderolabs.io/)), Talos Image Factory, root identity ([Dex](https://dexidp.io/)), [OpenEBS](https://openebs.io/) storage, the Cluster API (CAPI) management subtree, cert-manager, external-secrets, and Cilium CNI. Remote access uses the UniFi Dream Machine (UDM) built-in VPN.
- **`cluster1`** - the **on-prem bare-metal workload cluster** (6 nodes: `control-01`, `nv-01`, `worker-01` through `worker-04`) running Talos Linux with Kubernetes: all applications, Rook-Ceph distributed storage, OpenEBS storage, GPU/AI workloads (dual RTX 5090s on `nv-01`, 64 GB VRAM), media, communication, and observability.

## Architecture

### GitOps with Flux

Each cluster runs its own [Flux Operator](https://fluxcd.controlplane.io/operator/) instance syncing a dedicated path on the `main` branch of this repository:

| Cluster | Sync path | Flux distribution | Contents |
| --- | --- | --- | --- |
| `cluster0` | `clusters/cluster0` | Flux | Management plane: Dex, Omni, Image Factory, CAPI management subtree, cert-manager, external-secrets, OpenEBS, Cilium, network policies |
| `cluster1` | `clusters/cluster1` | Flux | Workloads: applications, Rook-Ceph and OpenEBS storage, CloudNativePG, AI/agents, observability, network policies |

Flux components on each cluster: Source Controller, Kustomize Controller, Helm Controller, Notification Controller.

### Repository Structure

```
clusters/
├── cluster0/                      # On-prem Talos management cluster (single node, 192.168.2.31)
│   ├── capi/                      # Cluster API management subtree (CAPI operator, Tinkerbell, providers)
│   │   ├── capi-providers/        # CAPI, CABPT, CACPPT, CAPT provider definitions
│   │   ├── clusters/management/   # Management cluster CRs (Hardware, Cluster, TalosControlPlane, CRS)
│   │   ├── infrastructure/        # CAPI operator and Tinkerbell manifests
│   │   └── sources/               # CAPI Helm and OCI sources
│   ├── flux-system/               # FluxInstance + sources
│   └── kubernetes/apps/
│       ├── auth/dex/              # Dex OIDC IdP (root identity for edge apps)
│       ├── cert-manager/          # Certificate issuance (ACME + CA issuers)
│       ├── ci/                    # Self-hosted GitHub Actions runners (org-scoped krops e2e; repo-scoped talos/wolf/hermes-agent) + docker-daemon-mirror
│       ├── external-secrets/      # External Secrets + 1Password Connect
│       ├── kube-system/cilium/    # Cilium CNI (L2 announcement, 192.168.2.31/32)
│       ├── network-policies/      # CiliumNetworkPolicies (two-tier: apps + infra)
│       ├── networking/            # agentgateway (cluster0-gateway) + Cloudflare DDNS
│       ├── omni/
│       │   ├── omni/              # Sidero Omni (Talos management plane for cluster1)
│       │   └── image-factory/     # Talos image factory
│       └── openebs/               # OpenEBS localpv host-path storage
└── cluster1/                      # On-prem bare-metal workload cluster (6 nodes)
    ├── flux-system/               # FluxInstance + sources
    └── kubernetes/apps/
        ├── ai-system/             # vLLM + kagent agents + substrate runtime + MCP server apps (incl. grafana-mcp, nogon-mcp) + agentgateway model routes (agentgateway-ai)
        ├── auth/                  # SSO stack (Pocket ID + OAuth2 Proxy)
        ├── biggs/                 # Tribute
        ├── cert-manager/          # Certificate issuance (ACME + CA issuers)
        ├── cnpg/                  # CloudNativePG databases + Barman Cloud
        ├── dragonfly/             # Redis-compatible cache
        ├── dreamcast/             # GPU game streaming (Fenrir/Wolf + NVIDIA GPU Operator + GPU Arbiter)
        ├── external-secrets/      # External Secrets + 1Password Connect
        ├── games/                 # Dedicated game servers (Windrose)
        ├── hermes/                # Hermes gateway (hermes.biggs.dog; hermes-agent + CNPG hermes-memory/state)
        ├── nogon/                # Nogon personal search (nogon.biggs.dog, cnpg-hister)
        ├── kritika/               # Kritika AI PR reviewer (kritika.biggs.dog + cnpg-kritika)
        ├── kube-system/           # Cilium (BGP), CoreDNS, NFD, GPU plugins, storage
        ├── liquidctl/             # NZXT Kraken Elite AIO fan/pump control (nv-01)
        ├── livekit/               # LiveKit SFU (WebRTC media server for MatrixRTC)
        ├── matrix/                # Continuwuity (Matrix) + Sable client
        ├── media/                 # Silo, Bookboss, Nsyncd
        ├── mindwtr/               # Mindwtr notes PWA + self-hosted sync server
        ├── network-policies/      # Tiered CiliumNetworkPolicies (apps + infra)
        ├── networking/            # k8s-gateway, lan-dns, agentgateway (wildcard-biggs-dog)
        ├── observability/         # VictoriaMetrics/Logs, Grafana Operator
        ├── openebs/               # Container-attached storage
        ├── renovate/              # Automated dependency updates
        ├── rook-ceph/             # Distributed storage (Rook Ceph + Ceph CSI driver)
        └── zot/                   # Zot pull-through cache registry (zot.biggs.dog, ceph-block)
```

## Cluster Nodes

### `cluster1` - on-prem bare metal

Six bare-metal nodes managed via self-hosted [Omni](https://omni.siderolabs.io/) running on `cluster0` (`omni.biggs.dog`, context `self-hosted`, cluster `biggs-dog`), all running **Talos Linux** with **Kubernetes**. This is where workloads and the GPU reside.

| Hostname | Role | CPU | RAM | GPU |
| --- | --- | --- | --- | --- |
| `control-01` | control-plane | AMD EPYC 4564P (16C / 32T) | 128 GB | AMD Radeon iGPU (Raphael, `1002:164e`, unused) |
| `nv-01` | worker | AMD Ryzen 7 7800X3D (8C / 16T) | 64 GB | **Dual NVIDIA GeForce RTX 5090** dGPUs (2x 32 GB = 64 GB VRAM: ASUS TUF in PCIE1, Zotac AMP Extreme Infinity upright in PCIE2; 4x time-slicing per card = 8 `nvidia.com/gpu` replicas) + AMD Radeon iGPU |
| `worker-01` | worker | Intel Core Ultra 5 225H (Arrow Lake-H, 14T) | 32 GB | Intel Arc Graphics iGPU (`8086:7d51`) |
| `worker-02` | worker | Intel Core i7-1360P (Raptor Lake-P, 16T) | 32 GB | Intel Iris Xe Graphics iGPU (`8086:a7a0`) |
| `worker-03` | worker | Intel Core i7-1360P (Raptor Lake-P, 16T) | 32 GB | Intel Iris Xe Graphics iGPU (`8086:a7a0`) |
| `worker-04` | worker | Intel Core Ultra 5 125H (Meteor Lake, 18T) | 32 GB | Intel Arc Graphics iGPU (`8086:7d55`) |

### `cluster0` - on-prem management node

A single-node Talos management cluster (`talos-mgmt-01` / `cluster0-cp-01`) on the LAN at `192.168.2.31`, running **Talos Linux** with **Kubernetes**. Bootstrapped using `knr-bootstrap` (knr-ops `local-talos` pattern) via Cluster API (CAPI) with Tinkerbell and Talos providers (`bootstrap.toml`). It hosts the Talos management plane (Omni), Talos Image Factory, root identity (Dex), and OpenEBS storage. Cilium advertises the node IP (`192.168.2.31/32`) via an L2 announcement policy shared between `cluster0-gateway` and `omni-siderolink`.

> **GPU notes (`cluster1`):** The Intel iGPUs are exposed to workloads via the Intel GPU device plugin for media transcoding. `nv-01` carries **dual NVIDIA GeForce RTX 5090 dGPUs** (64 GB total GDDR7 VRAM across an ASUS TUF in PCIe slot 1 and a Zotac AMP Extreme Infinity on a 900mm riser in PCIe slot 2, hosted on an ASRock X870E Taichi Lite with PCIe 5.0 x8/x8 bifurcation in a Lian Li O11D EVO XL chassis powered by a 1600W PSU). The NVIDIA GPU Operator slices each card into 4 replicas (8 schedulable `nvidia.com/gpu` replicas total). The `nvidia-gpu-tuning` DaemonSet (which capped clocks at 2600 MHz and board power at 550 W) has been removed; both RTX 5090s now run at stock settings (3105 MHz max boost, 600 W TDP). vLLM and the [Dreamcast game streaming stack](#dreamcast-game-streaming-stack) are arbitrated by the [GPU Arbiter](#gpu-arbiter) during gaming sessions to manage peak dual-card power draw and thermal headroom. `nv-01` runs a Samsung 9100 PRO 1TB install disk, a Realtek RTL8126 5GbE NIC (`enp9s0`), and a custom NVIDIA Talos build: the [shrinedogg/talos-nvidia-open-extension](https://github.com/shrinedogg/talos-nvidia-open-extension) system extensions (`nvidia-open-modules` / `-firmware` / `-toolkit`) on a matching custom Talos kernel published by the same repo (repo-signed so the kernel and modules share one signing key), factory-built via the schematic `b7513305...aab7`. The AMD integrated graphics on the Ryzen 7800X3D CPU is bypassed via `VK_DRIVER_FILES` so rendering and compute target the NVIDIA hardware exclusively.

> **Storage disk selection notes (`cluster1`):** Workers carry two NVMe drives. Linux NVMe drive enumeration order (`/dev/nvme0n1` vs `/dev/nvme1n1`) is unstable across reboots on multi-drive hosts. Talos install drives are pinned by hardware serial via `machine.install.diskSelector` in the Omni cluster template. Rook-Ceph OSDs (one Micron 7450 960 GB NVMe per worker) are pinned by persistent by-id paths (`/dev/disk/by-id/nvme-Micron_7450_..._<serial>`).

## Core Components

### Networking

| Cluster | Component | Description |
| --- | --- | --- |
| both | [Cilium](https://cilium.io/) | CNI (kube-proxy replacement). `cluster0`: L2 announcement + single-IP pool (`192.168.2.31/32`). `cluster1`: BGP peering with the UDM (ASN 64564 <-> 64563) advertising LoadBalancer IPs from `192.168.6.6-254`. |
| `cluster1` | [k8s-gateway](https://github.com/ori-edge/k8s_gateway) | Split-horizon DNS authoritative for `*.biggs.dog` (LB `192.168.6.6`, ClusterIP `10.101.183.97`, 2 replicas). Contains a hosts block mapping `omni.biggs.dog`, `dex.biggs.dog`, `factory.biggs.dog` to `192.168.2.31` locally before fallthrough to NextDNS. |
| `cluster1` | lan-dns | LAN resolver (CoreDNS, LB `192.168.6.16`): contains a hosts block for cluster0 edge names to `192.168.2.31`, forwards `biggs.dog` to k8s-gateway's ClusterIP (`10.101.183.97`), and forwards everything else to NextDNS over DoT (`tls://45.90.28.0`, `tls://45.90.30.0`). The UDM hands out `.6.16` via per-VLAN DHCP. |
| both | [Gateway API](https://gateway-api.sigs.k8s.io/) | Kubernetes ingress using Gateway API. `cluster1` runs `wildcard-biggs-dog` (LB `192.168.6.7`), fronted by UDM port forwards on 80/443. `cluster0` runs `cluster0-gateway` (LB `192.168.2.31`). |
| both | [AgentGateway](https://github.com/kgateway-dev/kgateway) | Gateway API implementation with OCI charts pinned to a verified build. The 1.x train cutover runs in parallel: a 1.x canary controller + `agentgateway1x-canary` Gateway (GatewayClass `agentgateway-canary`) with the CRDs already bumped to the 1.x line; plan in [`docs/agentgateway-1x-migration/`](docs/agentgateway-1x-migration/). |

`cluster1` DNS: LAN clients resolve `biggs.dog` via **lan-dns** (`192.168.6.16`), which forwards to k8s-gateway for internal VIPs and to NextDNS over DoT for everything else. In-cluster, **CoreDNS** (kube-dns, Talos-managed) forwards `biggs.dog` to k8s-gateway's ClusterIP (`10.101.183.97`), so pods resolve `*.biggs.dog` internally instead of hairpinning through Cloudflare. Both forward targets use the ClusterIP (not the LB VIP) to avoid a Cilium same-node LB hairpin failure when a resolver pod is co-located with k8s-gateway.

`cluster0` ingress is `cluster0-gateway` (`networking` namespace) with HTTPS listeners for `omni.biggs.dog`, `dex.biggs.dog`, and `factory.biggs.dog` (TLS terminated with per-host certs issued in the `networking` namespace via the `letsencrypt-prod` ClusterIssuer), plus a wildcard `*.biggs.dog` HTTP listener. Omni re-encrypts to its pod cert (HTTPS backend via BackendTLSPolicy).

**Service-specific gateways:**
- **internal-biggs-dog** (`cluster1`): LAN-only gateway (VIP `192.168.6.15`) for internal routes including `mcp.biggs.dog` and `mindwtr.biggs.dog`

### Storage (`cluster1`)

| Component | Description |
| --- | --- |
| [Rook-Ceph](https://rook.io/) | Distributed block storage cluster (`ceph-block` StorageClass, pool `ceph-blockpool` size 3) on four OSDs (Micron 7450 960 GB NVMe per worker). Rook Ceph with the ceph-csi-operator Driver and OperatorConfig CRs in git (`rook-ceph/csi-rbac/drivers.yaml`). Cluster fsid `37a406cf-68c2-4131-96e7-f7b7c050b2c4` preserved via mon-store adoption. |
| [OpenEBS](https://openebs.io/) | Container attached storage (localpv host-path provisioner on both clusters). |
| [Volsync](https://volsync.readthedocs.io/) | Backup and replication of persistent volumes to Backblaze B2. Cache PVCs pinned to `ceph-block`. |
| [Snapshot Controller](https://github.com/kubernetes-csi/external-snapshotter) | CSI volume snapshots. |
| NFS CSI Driver | NFS storage provisioner. |
| ZFS | ZFS volume management. |

### Database (`cluster1`)

| Component | Description |
| --- | --- |
| [CloudNativePG](https://cloudnative-pg.io/) | PostgreSQL operator for in-cluster databases (minimal Trixie image catalog). Clusters: pocket-id, renovate, bookboss, kagent, silo (3 instances, WAL archive + daily plugin backup), kritika, hermes-memory (pgvector), hermes-state, hister, and substrate (BYO store for the substrate runtime). |
| [Barman Cloud](https://pgbarman.org/) | CNPG plugin for PostgreSQL backup and recovery to object storage. |
| [Dragonfly](https://www.dragonflydb.io/) | Redis-compatible in-memory datastore. |

### Security and Secrets (both)

| Component | Description |
| --- | --- |
| [cert-manager](https://cert-manager.io/) | Certificate management with CA and ACME issuers (on both clusters). |
| [External Secrets](https://external-secrets.io/) | Sync secrets from external providers (on both clusters). |
| [1Password Connect](https://developer.1password.com/docs/connect/) | Secret backend for External Secrets. The `connect` chart is deployed on **both** clusters, with its `1password-credentials.json` and API `token` shipped as **SOPS-encrypted Secrets in Git** (decrypted in-cluster by Flux's `sops-age` key), not inline chart values. |
| [SOPS](https://github.com/getsops/sops) | Encrypted secrets (age key). The repo-wide age key is configured in `.sops.yaml`. |

### Network Policies (`cluster1` and `cluster0`)

Both clusters run a least-privilege [CiliumNetworkPolicy](https://docs.cilium.io/en/stable/security/policy/) posture. Policies live centrally in `apps/network-policies/policies/` and are wired through **two independent Flux Kustomizations** so the rollout can be staged and rolled back per-tier:

- **`cluster1`** - `network-policies-apps` (`policies/apps/`) covers application namespaces (auth, biggs, dragonfly, dreamcast, games, livekit, matrix, media, mindwtr, renovate). `network-policies-infra` (`policies/infra/`) covers infrastructure namespaces (networking, ai-system, cnpg-system, hermes, observability, rook-ceph, plus a scoped `kube-system` policy covering Hubble relay/UI pods). The `kritika` and `zot` namespaces are selected by the cnpg-system / ai-system infra policies (egress to CNPG and the gateway data planes) rather than their own files.
- **`cluster0`** - `network-policies-apps` covers auth (Dex) and omni. `network-policies-infra` covers networking (agentgateway), cert-manager, external-secrets, flux-system, and capi. Suspend independently with `flux suspend kustomization network-policies-infra` if the control plane regresses.

### Identity and SSO

The two clusters run different identity stacks:

**`cluster0` (management) - Dex** (`dex.biggs.dog`):
[Dex](https://dexidp.io/) is the root OIDC identity provider for the management plane, backing Omni and Image Factory. It runs stateless (`storage.type: memory`) with `enablePasswordDB: true` and a static admin user; clients and secrets are templated into the config from 1Password. Config lives in `clusters/cluster0/kubernetes/apps/auth/dex/`.

| Component | Description |
| --- | --- |
| [Dex](https://dexidp.io/) (`cluster0`) | Root OIDC IdP for management apps (Omni, Image Factory). Stateless, static admin user. |
| [Pocket ID](https://github.com/pocket-id/pocket-id) (`cluster1`) | Passkey-based OIDC provider at `id.biggs.dog` (Postgres via CNPG, uploads stored in database). |
| [OAuth2 Proxy](https://github.com/oauth2-proxy/oauth2-proxy) (`cluster1`) | OIDC client at `auth.biggs.dog`; forward-auth for apps with a shared `.biggs.dog` session cookie. |

On `cluster1`, protected apps attach an agentgateway `AgentgatewayPolicy` with `traffic.extAuth` that calls OAuth2 Proxy's `/oauth2/auth` endpoint and redirects unauthenticated users to Pocket ID sign-in. OAuth2 Proxy uses **Dragonfly (Redis) for session storage** so the browser cookie stays a small session ticket.

- **Forward-auth (`cluster1`, via OAuth2 Proxy):** Rook-Ceph dashboard, Bookboss, kagent UI, Mindwtr (browser PWA only; the `/v1` sync API uses bearer tokens for CLI and mobile sync).
- **Native OIDC (`cluster1`, direct Pocket ID client):** Grafana.

### Observability (`cluster1`)

| Component | Description |
| --- | --- |
| [VictoriaMetrics](https://victoriametrics.com/) | Metrics storage and monitoring (`victoria-metrics-k8s-stack`). |
| [VictoriaLogs](https://docs.victoriametrics.com/victorialogs/) | Log aggregation (single + collector charts; includes Talos kernel logs with GPU Xid alerting). |
| [Grafana Operator](https://grafana.github.io/grafana-operator/) | Grafana deployment and dashboard management. |

### System (`cluster1`)

| Component | Description |
| --- | --- |
| [Node Feature Discovery](https://kubernetes-sigs.github.io/node-feature-discovery/) | Hardware feature detection. |
| Intel GPU Plugin | Intel GPU device plugin for hardware media transcoding acceleration. |
| [NVIDIA GPU Operator](https://github.com/NVIDIA/gpu-operator) | NVIDIA device plugin with GPU time-slicing (driver and toolkit provided by Talos system extensions). |

### Management Plane (`cluster0`)

| Component | Description |
| --- | --- |
| [Omni](https://omni.siderolabs.io/) (Sidero) | In-cluster Talos management plane at `omni.biggs.dog`: UI, machine API (`:8090`), event sink (`:8091`), Kubernetes proxy (`:8100`), and Siderolink WireGuard (`:50180/udp`). Sole manager of `cluster1` nodes (which phone home over Siderolink). Backed by embedded etcd + SQLite PVCs on OpenEBS; OIDC login via Dex. |
| [Talos Image Factory](https://www.talos.dev/latest/learnmore/image-factory/) | Builds and signs custom Talos Linux images with cosign. Stateless HTTP service behind OAuth2 Proxy authenticated against Dex at `factory.biggs.dog`. Durable state in registry PVC on OpenEBS. |
| [Cluster API (CAPI)](https://cluster-api.sigs.k8s.io/) | The CAPI operator, core CAPI, CABPT, CACPPT, and CAPT (Tinkerbell) managing the single on-prem management node. |
| [Dex](https://dexidp.io/) | Root OIDC identity provider for Omni and Image Factory. See [Identity and SSO](#identity-and-sso). |
| [OpenEBS](https://openebs.io/) | Localpv host-path provisioner backing Omni and Image Factory persistent volumes. |
| Cloudflare DDNS | CronJob updating dynamic DNS. |
| [NVIDIA AIPerf](https://github.com/ai-dynamo/aiperf) | LLM inference benchmarking workload on `cluster0`: the AIPerf operator (git-sourced; upstream does not publish an OCI chart -- the in-repo chart path is the documented install, release-pinned) + a vendored JobSet benchmark the cluster1 vLLM endpoint (namespaces `aiperf-system` + `aiperf`). GitOps in `clusters/cluster0/kubernetes/apps/aiperf-operator` and `.../aiperf`. |

### Automation

| Component | Description |
| --- | --- |
| [Renovate](https://docs.renovatebot.com/) (`cluster1`) | Automated dependency updates (the `ghcr.io/mend/renovate-ce` image updates HelmRelease chart versions and container images). |

## Applications

| Category | Applications | Notes |
| --- | --- | --- |
| **Authentication** | Pocket ID, OAuth2 Proxy | Passkey-first OIDC SSO for applications |
| **Media** | Silo, Bookboss, Nsyncd | Content and book management (Silo on the omnibus image, digest-pinned) |
| **Communication** | LiveKit SFU, Continuwuity, Sable | WebRTC media server, Matrix homeserver, Sable Matrix web client |
| **Task Management** | Mindwtr, mindwtr-agent | Offline PWA + self-hosted sync server; GTD agent with MCP tools |
| **AI Gateway** | hermes | Hermes agent gateway (`hermes.biggs.dog` on the LAN-only internal gateway, upstream `nousresearch/hermes-agent` image, digest-pinned, OIDC dashboard via Pocket ID). Backed by CNPG `hermes-memory` (pgvector) + `hermes-state`; hosted model routes are authenticated with short-lived Pocket ID M2M JWTs minted by an in-namespace refresher CronJob; talks A2A/MCP to the kagent controller (`kagent-controller:8083`) |
| **AI Review** | kritika | Self-hosted AI PR reviewer at `kritika.biggs.dog` (reviews run on the local vLLM / Z.ai GLM coding plan, Postgres in CNPG `cnpg-kritika` with VectorChord) |
| **CI & Registry** | GitHub Actions runners, docker-daemon-mirror, zot | Self-hosted CI on `cluster0` (org-scoped krops e2e runner + repo-scoped runners for talos-nvidia-open-extension, wolf, and hermes-agent) and the `zot` pull-through cache registry on `cluster1` (`zot.biggs.dog`, `ghcr.io` + `cgr.dev` + `docker.io` through ceph-block, 24h gcDelay) |
| **Game Streaming** | Fenrir / Wolf | GPU-accelerated Moonlight streaming (see [Dreamcast Game Streaming Stack](#dreamcast-game-streaming-stack)) |
| **Game Servers** | Windrose Online | Dedicated MMO server on a Wine backend |
| **Search** | Nogon | Personal search engine over the pages you visit and files you keep (`nogon.biggs.dog` on the internal gateway; Pocket ID sign-in, access-token-gated API/MCP endpoint, CNPG `cnpg-hister` store) |
| **Hardware** | liquidctl | NZXT Kraken Elite AIO fan and pump curves on `nv-01` (privileged, raw USB HID) |
| **Other** | biggs | Tribute |

Detailed application deployment configurations are in `clusters/cluster1/kubernetes/apps/<namespace>/`.

## Dreamcast Game Streaming Stack

The `dreamcast` namespace is an on-demand, GPU-accelerated game-streaming platform built on [Games on Whales](https://games-on-whales.github.io/) Fenrir/Wolf. A [Moonlight](https://moonlight-stream.org/) client pairs with an in-cluster `moonlight-proxy`, and the `direwolf-operator` spins up a per-session pod (Wolf compositor + the app) on the NVIDIA node, encodes the desktop with NVENC, and streams it back over RTSP/RTP.

### Components

| Component | Description |
| --- | --- |
| [NVIDIA GPU Operator](https://github.com/NVIDIA/gpu-operator) | `gpu-operator` Helm chart with `driver` and `toolkit` disabled. On Talos the driver ships via the custom `nvidia-open-modules` system extension (from [shrinedogg/talos-nvidia-open-extension](https://github.com/shrinedogg/talos-nvidia-open-extension)) and the container toolkit via the matching `nvidia-open-toolkit` extension + machine config, so the operator only runs NFD + device plugin (its end-to-end CUDA workload validation is skipped: production vLLM holds nearly all VRAM, so the `vectorAdd` check cannot pass). The dual physical RTX 5090 GPUs are **time-sliced into 4 replicas each (8 total `nvidia.com/gpu` replicas)**. vLLM requests five replicas (tensor-parallel 2 across both cards) and two replicas serve an active session's Wolf sidecar + game container. vLLM is scaled to 0 during gaming sessions by the [GPU Arbiter](#gpu-arbiter) to maintain thermal and power stability across the dual-card chassis. |
| [Fenrir / direwolf-operator](https://github.com/games-on-whales/fenrir) | Operator (OCI HelmRelease) that reconciles `App`/`User`/`Session`/`Pairing` CRDs and creates session pods. Fronted by `moonlight-proxy`. Forked as `docker.io/shrinedogg/operator` (multi-user pairing, per-session RTP port blocks, pod-private `/dev/input` via wolf-agent, ready-pod gate + wolf API timeouts, and per-App `NVIDIA_VISIBLE_DEVICES` GPU pinning) and `docker.io/shrinedogg/moonlight-proxy` (multi-user pairing, 120s `/launch` wait, HEVC Main10 advertisement for HDR). Session pods get a pod-private `/dev/input` populated per-session by `docker.io/shrinedogg/wolf-agent`, so concurrent sessions never see each other's controllers. |
| [Wolf](https://games-on-whales.github.io/wolf/) | Per-session streaming sidecar: Wayland compositor, GStreamer + NVENC video pipeline, PulseAudio capture, and virtual input. Forked as `docker.io/shrinedogg/wolf` (Fedora base, HDR/HEVC Main10 chain with `WOLF_ENABLE_HDR` enabled). |
| [gpu-arbiter-operator](https://github.com/shrinedogg/gpu-arbiter-operator) (custom) | controller-runtime operator (`docker.io/shrinedogg/gpu-arbiter-operator`) that reconciles a cluster-scoped `GPUArbiter` CR: scales the `vllm` Deployment to 0 whenever a `direwolf-worker` session pod appears in `dreamcast`, and back to 1 when idle, then lifts the `gpu.biggs.dog/await-vram` scheduling gate once VRAM is free. See [GPU Arbiter](#gpu-arbiter). |

### GPU Arbiter

The [`gpu-arbiter-operator`](https://github.com/shrinedogg/gpu-arbiter-operator) reconciles a cluster-scoped `GPUArbiter` CR (`cluster1`) to coordinate resource allocation between heavy vLLM inference and interactive Moonlight/Wolf streaming sessions on `nv-01`, managing peak dual-5090 power and thermal loads and preventing Xid 109 driver timeouts:

1. **Scales vLLM** to 0 when gaming pods appear, back to 1 when idle.
2. **Lifts the scheduling gate** (`gpu.biggs.dog/await-vram`) once VRAM is freed.

**Deployment:** `clusters/cluster1/kubernetes/apps/dreamcast/gpu-arbiter-instance` and `gpu-arbiter-operator`. Image: `docker.io/shrinedogg/gpu-arbiter-operator`. Query status with `kubectl get gpuarbiter cluster1`.

### Defined Apps

Three gaming apps per user under `fenrir/app/apps.yaml` (user `joey`) and `fenrir/app/apps-stacie.yaml` (user `stacie`), each with its own `User` CR and pin URL: **Firefox** (reference app), **Test Ball** (synthetic videotestsrc), and **Steam** (Big Picture under Sway + persistent 200Gi `/home/retro` PVC + DLSS via an `nvngx-bridge` initContainer). The fenrir `GitRepository` is pinned to a full commit SHA (`flux-system/sources/fenrir-git.yaml`). See [NOTES.md](docs/NOTES.md#dreamcast-engineering-notes) for details.

### Forked Images

See [NOTES.md](docs/NOTES.md#forked-images) for the list of patched Dreamcast images (direwolf-operator, moonlight-proxy, wolf-agent, wolf, gpu-arbiter-operator) and why they diverge from upstream. Session pods tolerate the `nv-01` GPU taint (`nvidia.com/gpu=true:NoSchedule`); App CRs deliberately omit `/dev/input` because it is populated per-session by the wolf-agent.

## AI and Agents

The `ai-system` namespace runs a fully local, GPU-accelerated agentic-ops stack: an OpenAI-compatible LLM served in-cluster by [vLLM](https://github.com/vllm-project/vllm), and [kagent](https://kagent.dev/) agents that use it to inspect and troubleshoot the cluster over MCP. No inference leaves the cluster. Per-task agent routing for this repo is documented in [`.rules`](.rules).

### Components

| Component | Description |
| --- | --- |
| [vLLM](https://github.com/vllm-project/vllm) | OpenAI-compatible inference server pinned to `nv-01`, running tensor-parallel 2 across both RTX 5090s (requests 5 of the 8 time-sliced `nvidia.com/gpu` replicas so the CDI device plugin spans both cards). Scaled to 0 during [Dreamcast](#dreamcast-game-streaming-stack) sessions by the [GPU Arbiter](#gpu-arbiter) and back to 1 when idle. Serves [`RadixArk/Qwen4-35B-A3B-NVFP4`](https://huggingface.co/RadixArk/Qwen4-35B-A3B-NVFP4) (served as `qwen 3.8 - local`) - a third-party NVFP4 quant of the **Qwen4-35B-A3B MoE** (~3B active per token; 30 Gated DeltaNet + 10 sparse-attention layers): routed experts at NVFP4, the 20B n-gram table at FP8, everything else BF16. Image `docker.io/vllm/vllm-openai:qwen4` (unreleased Qwen4 build, CUDA 13.2, digest-pinned; no numbered vLLM release serves this model yet). 11 shards, 46.9 GB; about 25.5 GB of tensor weights on the GPUs (vLLM measured 12.55 GiB loaded per card); the 19.07 GiB n-gram table stays in the files on the PVC and is read per step (`--engram-config '{"disk_offload": true}'`; the default host-memory copy is what OOM-killed the first attempt at the pod memory limit). **1M context** served (`--max-model-len=1048576`, the model's native window; raised from 262K in 2026-12 and not yet measured at 1M under load). The first boot, at 262K, measured 14.96 GiB of KV cache per card (29.9 GiB across both) and 1,984,035 tokens in the pool: 7.57 full-length 262K sequences, about 1.9 full-length 1M sequences. `--gpu-memory-utilization 0.92` per card, `--max-num-seqs 16`, `--max-cudagraph-capture-size 16`, `--max-num-batched-tokens 8192`, `--kv-cache-dtype fp8`, `--tool-call-parser qwen4` + `--reasoning-parser qwen4`, `--enable-auto-tool-choice`, `--enable-prefix-caching`, `--trust-remote-code` (loads the model repo's Qwen4 tokenizer code), `--language-model-only` (skips the vision encoder), MTP speculative decoding. |
| [kagent](https://kagent.dev/) | Agent framework and controller (the 1.0-line chart, CRDs git-sourced from `kagent-dev/kagent`, API group `api.kagent.dev/v1alpha3`; the current agent manifests use the 1.0-line `template.inline` schema). Agents are `kind: Agent` CRs on shared `Harness`es (golang-adk) instead of the old built-in chart agents. Modeled via ModelConfig `default-model-config` (`qwen 3.8 - local`) which routes through agentgateway (`internal-biggs-dog` data plane, port 8445, `/v1`) to the local vLLM. Exposes an MCP server over a LAN-only HTTPRoute (`kagent-mcp` at `https://mcp.biggs.dog/mcp` on the internal gateway `internal-biggs-dog`, VIP 192.168.6.15) plus a UI (`kagent.biggs.dog`) behind OAuth2 Proxy forward-auth. Backed by CNPG Postgres with pgvector for long-term vector memory. Embedding model: `BAAI/bge-m3` via the `embeddings` service (CPU-only Infinity deployment). |
| **Substrate runtime** (kagent ATE / actor runtime) | Control plane for **sandboxed agent code execution via gVisor**, deployed in `ai-system` (the 1.0-line `substrate` and `substrate-podcert` charts, plus git-sourced `substrate-crds` from `kagent-dev/substrate`). Components: `ate-controller`, `ate-api-server`, the `atelet` worker DaemonSet (re-pointed at the release-local `api` service, `api.ai-system.svc:443`), and `atenet-router`/atenet egress; the atenet router enforces a SPIFFE ingress allowlist on session dispatch (identity-less or unlisted sources are rejected). Pod identity is mTLS via the `substrate-podcert` podcertificate controller (no JWT/JWKS; the old digest-pinned `ateapi` fork is gone). Snapshots and the gVisor runtime asset live on durable Backblaze B2 (`biggs-dog/substrate/...`); the in-cluster rustfs store is disabled. Postgres is BYO via CNPG `cnpg-substrate`. A `WorkerPool` (`kagent-default`, `sandboxClass: gvisor`) runs the gVisor worker image (`ateworker-gvisor`, the 1.0-line rename of `ateom-gvisor`), pinned in lockstep with the control plane, and is managed by kagent. Torn down 2026-10-09 and re-enabled with this stack on 2026-10-10 (issue #594); the stack has since moved to the 1.0 line (kagent and substrate paired in lockstep, kagent BYO Postgres in CNPG `cnpg-kagent`, 13 agent manifests on the 1.0-line schema). |
| flux-mcp / `flux-agent` | Custom read-only kagent `Agent` wired to the Flux Operator MCP server for GitOps inspection and reconciliation root-cause analysis (`clusters/cluster1/kubernetes/apps/ai-system/flux-mcp/`). Per-agent memory disabled to avoid saturating context with tool schemas. |
| victoria-metrics-mcp / `vm-agent` | Custom kagent `Agent` backed by the VictoriaMetrics MCP server: PromQL/MetricsQL query access, alerting rule inspection, TSDB cardinality analysis (`clusters/cluster1/kubernetes/apps/ai-system/victoria-metrics-mcp/`). |
| exa-mcp / `exa-agent` | Custom kagent `Agent` backed by the Exa MCP server: web search, code discovery, company research (`clusters/cluster1/kubernetes/apps/ai-system/exa-mcp/`). Long-term memory enabled with context compaction at 80K tokens. |
| codebase-memory-mcp / `codebase-agent` | Custom kagent `Agent` backed by codebase-memory-mcp: structural code intelligence over indexed repos (biggs.dog), auto-synced via git-sync sidecar. stdio-only upstream wrapped in `mcp-proxy` bridge (`clusters/cluster1/kubernetes/apps/ai-system/codebase-memory-mcp/`). |
| mindwtr-mcp / `mindwtr-agent` | Custom kagent `Declarative` Agent backed by the Mindwtr MCP server (`mindwtr-mcp`): GTD task management with CRUD access to the Mindwtr SQLite database. Runs with `executeCodeBlocks` enabled, 30-day vector memory, and context compaction at 80K tokens (`clusters/cluster1/kubernetes/apps/ai-system/mindwtr-mcp/`). |
| grafana-mcp | The Grafana MCP proxy (the `mcp-grafana` image, tag tracked by Renovate) deployed as a static app in `ai-system/grafana-mcp/: dashboards, metrics, and on-call tools backing the `observability-agent`'s `RemoteMCPServer`. The 1.0-line kagent chart dropped the old grafana-mcp subchart (whose image reference never resolved on the registry), so the proxy was restored as a static app (PR #888) with its Grafana token from the `kagent-grafana-mcp-token` ExternalSecret. |
| nogon-mcp / `nogon-agent` | Custom kagent `Agent` backed by the Nogon MCP server: personal-history search over the pages the user has visited and the files they keep, served by the `nogon` app (access-token-gated MCP endpoint; Pocket ID sign-in for the browser) (`clusters/cluster1/kubernetes/apps/ai-system/nogon-mcp/`). |
| [agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) | SIG-Apps `Sandbox` CRD + controller (`agents.x-k8s.io`, `controller.extensions: true`). Provides isolated, stateful single-pod runtimes for classic `kind: Agent` CRs that opt into `executeCodeBlocks`. |
| embeddings | CPU-only Infinity embedding server serving `BAAI/bge-m3` for kagent's long-term vector memory. CPU-only to reserve dual-GPU VRAM for LLM inference and game streaming while avoiding contention. |
| agentgateway-ai model routes | AgentGateway data-plane routes for external model providers - `minimax`, `mistral`, `glm` (Z.ai) - and kagent actor routes `model-actors` / `model-actors-glm` / `model-actors-vllm`, with the client-facing model routes served by the 1.7.0 canary Gateway `agentgateway1x-canary` (dual-accept JWT/API-key auth during the 1.x migration window) and the actor routes (ports 8443-8445) remaining on `internal-biggs-dog` (`clusters/cluster1/kubernetes/apps/ai-system/agentgateway-ai/`). |

**Available agents** (`kubectl get agents -n ai-system`):

All 13 agents are `kind: Agent` CRs (`api.kagent.dev/v1alpha3`) running on shared golang-adk `Harness`es (git-managed in `kagent/app/harnesses.yaml`), invocable via the kagent MCP server:

- **MCP custom agents**: `flux-agent`, `vm-agent`, `exa-agent`, `codebase-agent`, `mindwtr-agent`, `nogon-agent`. The two cilium agents (`cilium-debug-agent`, `cilium-policy-agent`) are defined statically in `clusters/cluster1/kubernetes/apps/ai-system/kagent/cilium-agents/` with generic `k8s_*` tools alongside Cilium tools. `codebase-agent` lives in `clusters/cluster1/kubernetes/apps/ai-system/codebase-memory-mcp/`; `nogon-agent` in `clusters/cluster1/kubernetes/apps/ai-system/nogon-mcp/`. The `grafana-mcp` app (components table above) is a `RemoteMCPServer` proxy for the `observability-agent`, not an Agent CR.
- **Cluster-ops agents** (formerly `SandboxAgent`s on the substrate runtime, now plain `Agent` CRs in `clusters/cluster1/kubernetes/apps/ai-system/kagent/substrate-agents/`, gVisor-sandboxed via the substrate WorkerPool): `k8s-agent`, `helm-agent`, `promql-agent`, `observability-agent`, `cilium-manager-agent`.

See [`.rules`](.rules) for agent selection by task domain and live invocability status.

## Networking Configuration

### BGP Peering (`cluster1`)

`cluster1` uses Cilium BGP to peer with the UDM router (ASN 64563, `192.168.1.1`) from Cilium ASN 64564, advertising LoadBalancer IPs from the pool `192.168.6.6-254` (off-subnet from the nodes on `192.168.2.0/24`, so VIPs route via the UDM). k8s-gateway has **fallthrough enabled** with NextDNS resolvers (`45.90.28.232` / `45.90.30.232`) so external `biggs.dog` names resolve to public DNS. Before fallthrough, a local hosts block resolves `omni.biggs.dog`, `dex.biggs.dog`, and `factory.biggs.dog` to `192.168.2.31` (the cluster0 node), preventing Cloudflare 403 challenge pages on gRPC calls. See [NOTES.md](docs/NOTES.md#networking-stack) for details.

### Management Ingress (`cluster0`)

`cluster0` advertises its node IP (`192.168.2.31/32`) via a Cilium L2 announcement policy shared with `omni-siderolink`. `cluster0-gateway` provides TLS termination for `omni.biggs.dog`, `dex.biggs.dog`, and `factory.biggs.dog` via certificates issued by the `letsencrypt-prod` ClusterIssuer.

## Secret Management

Secrets follow a three-tier model:

1. **SOPS with age encryption** - Git-committed secrets (the four `onepassword-connect-*.yaml` files holding the 1Password Connect credentials and API token, under `clusters/*/kubernetes/apps/external-secrets/`). Configured in `.sops.yaml`.
2. **External Secrets + 1Password** - Runtime secrets from 1Password vaults via 1Password Connect (the `connect` chart on both clusters).
3. **cert-manager** - Automatic certificate issuance and renewal (ACME Let's Encrypt, CA issuer).

See [NOTES.md](docs/NOTES.md#security-model) for details.

## Getting Started

### Prerequisites

- Kubernetes cluster(s)
- [Flux CLI](https://fluxcd.io/flux/cmd/)
- [SOPS](https://github.com/getsops/sops) with the age key for decryption
- 1Password Connect credentials

### Bootstrap

Each cluster bootstraps via Flux Operator syncing from:

```
https://github.com/shrinedogg/biggs.dog.git
```

- `cluster0` bootstraps via `knr-bootstrap local-talos` using `bootstrap.toml` syncing `clusters/cluster0/capi`, then widens to `clusters/cluster0`.
- `cluster1` is managed by self-hosted Omni on `cluster0` and syncs `clusters/cluster1`.

Flux automatically reconciles desired state based on manifests in each path. Secrets are decrypted by SOPS (age key) before Flux applies them.

## Dependency Updates

Dependency updates are managed by Renovate using the repository config in `renovate.json` (the `ghcr.io/mend/renovate-ce` image).
It updates Flux `HelmRelease` chart versions (HelmRepository and OCI-based sources) and container images referenced in Kubernetes manifests, including the media stack under `clusters/cluster1/kubernetes/apps/media/`.

## App Structure Pattern

Each application follows a consistent pattern:

```
<namespace>/
├── kustomization.yaml    # Namespace-level kustomization
├── namespace.yaml        # Namespace definition
└── <app>/
    ├── ks.yaml           # Flux Kustomization
    └── app/
        └── helmrelease.yaml (or raw manifests)
```

## License

Personal homelab configuration. Feel free to use as reference.
