# Engineering Notes

This document contains detailed architectural decisions, engineering notes, and historical context that is less critical for operators but helpful for maintainers and contributors.

> **Two clusters.** The homelab is split across `cluster0` (an on-prem single-node **Talos management cluster** at LAN IP `192.168.2.31`, running Cilium with L2 announcement) hosting Dex, Omni, Talos Image Factory, cert-manager, external-secrets, OpenEBS, CAPI management subtree, and CiliumNetworkPolicies (two-tier: apps + infra); and `cluster1` (the **on-prem 6-node bare-metal** workload cluster running Cilium BGP -> UDM, with `192.168.6.0/24` VIPs) hosting all applications, storage, GPU/AI, and observability. Remote administration uses the UDM built-in VPN (NetBird has been retired). Flux pruning is disabled on both root syncs as a safety measure. Most sections below describe `cluster1` workloads; cluster-specific notes are called out inline.
>
> **Note**: `cluster1` node specs (Talos Linux version, Kubernetes version, OS versions) in `README.md` are managed via Omni and reflect state at time of documentation. For live cluster versions, use `kubectl version` and check the Omni console (run in-cluster on `cluster0` at `omni.biggs.dog` - see [System and Hardware](#system-and-hardware)). This Git repo drives desired state for workloads, not node OS versions.

## Dreamcast Engineering Notes

### Forked Images

Getting the GPU-accelerated game streaming stack working end-to-end required forking the Games on Whales operator ([shrinedogg/fenrir](https://github.com/shrinedogg/fenrir)) plus several cluster-specific config decisions. Images are built locally and published to Docker Hub; tags advance with each release, so the table describes the features instead of the version pins.

| Image | Notes |
| ----- | ----- |
| `docker.io/shrinedogg/operator` | Retries stream reconciliation (upstream stalls the session until the 1-minute reaper kills it whenever the agent is not up on the first try) and prunes stale `trackedSessions` entries that spam logs. The user controller publishes the proxy pin URL into `User.Status.PublicPinURL` for multi-user pairing; each concurrent session gets a per-session port block and a pod-private `/dev/input`; sends `client_settings.motion_controller_override` (wolf parses `client_settings` strictly, so operators without the field fail every `AddSession` and the reaper kills the session pod ~60s after launch); gates stream setup on a ready session pod (a fresh Deployment's transient 0/0 status used to pass) with a 5s connect / 30s request timeout on wolf API calls (without both, the first dial could hit a ClusterIP the CNI had not programmed yet and hang ~130s, past the reaper); and per-App `NVIDIA_VISIBLE_DEVICES` GPU pinning (joey's steam app pinned to GPU 0 for the cross-GPU import test). |
| `docker.io/shrinedogg/moonlight-proxy` | Raises the `/launch` wait from 25s to 120s (a cold start — image pull + Wolf boot + agent readiness — exceeds 25s, so upstream returned 500 and the client cancelled the session). Multi-user pairing: the pin page collects a username and binds the pairing to that `User` CR (replaces the hardcoded `alex`); advertises HEVC Main10 for HDR streaming. |
| `docker.io/shrinedogg/wolf-agent` | Implements Wolf's `fake-udev` mechanism in Go: on device hotplug it writes `/run/udev/data` entries and broadcasts synthetic libudev netlink events in the pod netns so SDL/Steam detect controllers. |
| `docker.io/shrinedogg/wolf` | Built from [shrinedogg/wolf](https://github.com/shrinedogg/wolf) branch `feat/hdr-hevc-main10` (Fedora base, C++20) plus the HDR/HEVC Main10 chain, with `gst-wayland-display` built from [shrinedogg/gst-wayland-display](https://github.com/shrinedogg/gst-wayland-display) (10-bit HDR chain, wl_drm conditional-advertise fix preserved) and the fork's Dockerfile customizations re-applied on the Fedora base (gst fork pin, `ninja -j2` QEMU OOM fix, `GST_WAYLAND_DISPLAY_ENABLE_10BIT=1`). Early builds were a `wolf:stable` + wl_drm-fix overlay; later releases add the upstream stable fixes (RTSP crash on client reset, resume instead of relaunch, input isolation) and the dormant HDR path (active only with `WOLF_ENABLE_HDR`). Requires the operator's motion-controller-override support (see the operator row). |
| `docker.io/shrinedogg/gpu-arbiter-operator` | Go/controller-runtime port of the original bash `gpu-arbiter`; scales `vllm` to 0 during sessions and lifts the VRAM scheduling gate. Scaling uses the `deployments/scale` subresource (a backwards `client.MergeFrom` merge patch had emitted `replicas:null`, defaulting back to 1) and status is written with a full `Status().Update()` so zero-valued fields clear. |

### Defined Apps Detail

**Firefox** (reference app)
- Validates the GPU/video path end-to-end with a real browser workload.

**Test Ball** (synthetic testing)
- A `videotestsrc` pattern with no app container.
- Isolates the Wolf/NVENC encode path from actual app rendering.
- Useful for diagnosing video pipeline issues without needing a full desktop app.

**Steam** (gaming)
- Big Picture mode via Sway (lightweight Wayland compositor). Gamescope was tried (forces fullscreen on a single virtual display) but its Vulkan compositing on the dGPU triggered NVRM Xid 109 (CTX SWITCH TIMEOUT) -> UE5 GPU crash (Fatal error!) on every launch; under Sway the game runs without that crash. Sway's original wl_drm abort is fixed by the patched wolf image.
- Persistent 200Gi `host-path` PVC at `/home/retro` survives session restarts, storing login, library, and installed games (joey and stacie each get their own; the two bind independently against nv-01's root disk).
- DLSS support under Proton (via NVIDIA wine NGX bridge DLLs restored in a separate 4Gi `nvngx-cache` PVC).

### GPU Time-Slicing and vLLM

`nv-01` is equipped with **dual NVIDIA GeForce RTX 5090 dGPUs** (32 GB each, 64 GB total GDDR7 VRAM):
1. **ASUS TUF Gaming GeForce RTX 5090** (32 GB, PCIe slot 1, direct, Gen5 x8)
2. **Zotac GAMING GeForce RTX 5090 AMP Extreme Infinity** (32 GB, PCIe slot 2 via 900mm Gen5 riser, upright mount, Gen5 x8)

Hosted on an **ASRock X870E Taichi Lite** motherboard (PCIe 5.0 x8/x8 bifurcation, wide 4-pitch / 81 mm slot spacing, no M.2 lane-sharing conflict) in a **Lian Li O11D EVO XL** chassis with a 1600W PSU.

The GPU Operator configures 4x time-slicing per physical GPU, providing **8 total schedulable `nvidia.com/gpu` replicas** across the node:
1. Five held by vLLM: the CDI device plugin ignores a pod-level `NVIDIA_VISIBLE_DEVICES=all`, so vLLM requests 5 replicas to pigeonhole across both cards (4 per card) for tensor-parallel 2 (12.55 GiB of weights and a 14.96 GiB fp8 KV pool per card for Qwen4-35B-A3B-NVFP4, both measured; its 19.07 GiB n-gram table stays in the checkpoint files on disk).
2. Two replicas for an active Dreamcast gaming session (one for the Wolf sidecar, one for the game container).

The `nvidia-gpu-tuning` DaemonSet that previously held one replica and applied `-pm 1 -lgc 0,2600 -pl 550` has been removed; the GPUs now run at stock settings (3105 MHz max boost, 600 W TDP) and all 8 time-sliced replicas are available to workloads.

When a gaming pod spins up, the `gpu-arbiter-operator` scales vLLM to 0. Even with 64 GB across two cards, arbitration manages peak board power (~1100-1200W transient under dual full load), chassis thermals, and prevents NVRM Xid 109 context switch timeouts under concurrent heavy graphics and compute workloads.

### DCGM Metrics and Gate Lifting

The `gpu-arbiter-operator` removes the `gpu.biggs.dog/await-vram` scheduling gate via a three-condition precedent:

1. **vLLM down** (~1-2s latency) - the primary signal.
2. **Free VRAM threshold** (`min(DCGM_FI_DEV_FB_FREE)` across monitored GPUs via VictoriaMetrics, ~30s lag) - the secondary signal. `min`, not `max`: with vLLM holding BOTH cards (tensor-parallel 2), `max()` reports whichever card is idler and would lift the gate while the other card still has vLLM's VRAM allocated. Only when every card has `freeMiB` available is a session admitted.
3. **Safety timeout** (`spec.timeoutSeconds`, default 45s) - fallback if metrics are stale or missing.

If any condition holds, the gate lifts and the pod can schedule. This degrades gracefully: even if DCGM exporter stalls or metrics lag, the session will not hang indefinitely.

### Dreamcast on Kubernetes: Implementation Notes

Getting the full stack running required several insights:

- **LB IP sharing** - the operator's `--lb-sharing-key` is aligned to `direwolf` so Cilium LB-IPAM hands every per-session RTP Service the same external IP as the proxy. Mismatched keys split the IP and the RTSP handshake times out (macOS errno 60).
- **GPU on the app container** - the game container needs its own `nvidia.com/gpu` request; CDI driver/device injection is per-allocated-container, so without it the app has no render node and produces a black stream.
- **GPU workload arbitration with vLLM (`gpu-arbiter`)** - coordinates workload lifecycle between vLLM and Dreamcast gaming sessions on `nv-01`. Scaling uses the `deployments/scale` subresource; a backwards `client.MergeFrom` previously emitted `{"spec":{"replicas":null}}`, deleting the field so it defaulted back to `1` and vLLM never actually scaled down; and status is written with a full `Status().Update()` rather than a JSON merge patch so zero-valued `omitempty` fields like `gamePods` clear instead of going stale. Arbitration avoids simultaneous peak power draw across both 5090s and protects against Xid 109 context switch timeouts during sessions.
- **`GBM_BACKENDS_PATH`** - set on both the Wolf sidecar and the Steam container; the CDI hook drops the NVIDIA GBM backend in `/usr/local/lib/gbm` while Mesa only searches its own backend dir (`/usr/lib64/gbm` on the Fedora base wolf image, `/usr/lib/x86_64-linux-gnu/gbm` on the old Ubuntu base).
- **Patched Wolf compositor (wl_drm fix)** - Wolf's `gst-wayland-display` advertised both the legacy `wl_drm` global and `zwp_linux_dmabuf_v1` v4 feedback; nested wlroots (Sway 0.19+) binds both and aborts on the duplicate device announcement (`assert(wl->drm_render_name == NULL)`). The patched `shrinedogg/wolf` image skips `wl_drm` when dmabuf v4 feedback is active (legacy clients can opt back in with `GST_WAYLAND_DISPLAY_ADVERTISE_WL_DRM=1`). This was needed to try Sway as the compositor; the Steam app now runs under Gamescope instead, but the patch stays deployed so Sway remains a working option (and Gamescope's Wayland client path is unaffected either way).
- **Gamescope and Vulkan device pinning (`VK_DRIVER_FILES`)** - `nv-01` physically exposes three GPU adapters: the AMD Ryzen 7800X3D integrated graphics (RADV `RAPHAEL_MENDOCINO`, PCI `1002:164e`, `/dev/dri/renderD128`) and the dual RTX 5090 dGPUs (`10de:2b85`, `/dev/dri/renderD129` and `renderD130`). Because the Steam container is privileged (for `uinput` hotplug), it sees all adapters. Mesa's Vulkan loader enumerates AMD as device 0 by default, causing Gamescope to abort on modifier negotiation. Setting `VK_DRIVER_FILES=/etc/vulkan/icd.d/nvidia_icd.json` restricts the Vulkan loader strictly to the NVIDIA ICD so only the RTX 5090s are exposed to Steam, DXVK, vkd3d, and Gamescope.
- **`/dev/shm` sizing** - a 4Gi memory-backed `emptyDir` at `/dev/shm`; the 64Mi runtime default exhausts instantly under Steam's CEF UI, yielding a black screen with only a cursor.
- **User namespaces** - Steam's pressure-vessel runtime requires `user.max_user_namespaces`, which Talos defaults to `0`. Enabled via a per-machine Omni config patch (`520-cm-<machine-uuid>-user-namespaces`, `user.max_user_namespaces: "11255"`) on every node; the template lives in the gitignored `.omni/cluster1/self-hosted/cluster-template.yaml`, not in the reconciled tree. The patch is keyed by machine UUID, so re-enrolling a node under a new UUID (nv-01 after its board swap) silently drops it: Steam then exits with code 71 in a 2s restart loop and `console-linux.txt` says `Steam now requires user namespaces to be enabled`. Check with `cat /proc/sys/user/max_user_namespaces` from any pod on the node; `omnictl cluster template diff` shows the missing ConfigPatch. Also used by the `auth` workload, which runs with `hostUsers: false` so its containers' root maps to an unprivileged host UID.
- **Privileged Steam container** - Wolf hotplugs `uinput` devices mid-session; Kubernetes has no equivalent of Docker's `device_cgroup_rules`, so the container must be privileged to open the late-appearing `/dev/input/event`* nodes.
- **Root Wolf entrypoint** - a ConfigMap (`wolf-entrypoint.yaml`) shadows the GOW `/entrypoint.sh` to force the Wolf sidecar to run as root, avoiding the upstream `gosu`/`supervisord` privilege-drop crash loop. (Re-declaring `PUID`/`PGID`/`UNAME` is rejected by server-side apply as duplicate map keys.)
- **DRM render-node override** - `wolfConfig.runtimeVariables.renderNode` defaults to `/dev/dri/renderD129`, but with two 5090s the device plugin may allocate the Wolf sidecar the other card, and CDI injects only that card's node (`renderD130`) with host numbering (`renderD128` does not exist inside the container). With a node that is not present Wolf fails GPU vendor detection, falls back to software x264/x265, and `waylanddisplaysrc` cannot open the node, so the Wayland display never starts: the app container loops on `Waiting for wayland display...` and Moonlight connects (RTSP/audio work) but shows no video. The root entrypoint ConfigMap (`wolf-entrypoint.yaml`) therefore checks `WOLF_RENDER_NODE` at boot and, if absent, exports the injected NVIDIA render node (vendor `0x10de` in `/sys/class/drm`) before starting Wolf. Wolf reads the variable once at config load and every session app inherits it. With the sidecar now privileged (below) every host node is visible, so `renderD129` is always present; the autodetect stays as the unprivileged fallback. On `renderD129` the whole session (compositor, NVENC, Sway's dmabuf device, Vulkan device 0) lands on the slot-1 card, but `renderNode` itself places only the compositor and its CUDA context: the rest lands there because slot 1 is also the first NVIDIA device (next bullet).
- **One card per Steam session (`PIN_TO_WOLF_GPU`, `NVENC_ELEMENTS`)** - `renderNode` places only Wolf's compositor and its CUDA context. The privileged app container holds the device nodes of both 5090s, so a client that picks its own GPU takes the first card, and Wolf's default NVENC elements (`nvh264enc`/`nvh265enc`/`nvav1enc`) are bound to the first CUDA device. Measured on 2027-01-01 (driver 620.70.06) with `stacie-steam` on `renderD130`: Path of Exile 2 and both users' NVENC sessions ran on the slot-1 card (DCGM: GPU 1 at 4-7 % load and 1,050-1,803 MiB with encoder load 0, GPU 0 up to 15,722 MiB), and the kernel logged 45 `Failed to import NVKMS memory to GEM object` errors for GPU ID `0x300`, all inside those sessions (a dma-buf from the other card that this card's DRM device could not take). Two opt-in switches fix it (PR #1056). `PIN_TO_WOLF_GPU: "true"` on the App makes the start script remove the other NVIDIA card's `/dev/nvidiaN`, `cardN` and `renderDN` from the app container's own `/dev`. It takes the card from `$XDG_RUNTIME_DIR/wolf-render-node`, which the wolf entrypoint writes, and the device minor from `/proc/driver/nvidia/gpus/<pci>/information`, because the minors are crossed on nv-01 (`0000:01:00.0` is `/dev/nvidia1`). If it cannot resolve the card it removes nothing. `NVENC_ELEMENTS=autogpu` on the User's wolf sidecar makes the entrypoint rename the NVENC elements in `config.toml` to `nvautogpu*enc`, which encode on the CUDA context of the incoming frame. Without the env the entrypoint puts Wolf's names back, so deleting the env entry is the rollback; reverting the entrypoint itself would leave the new names on the volume. Both switches reach a session only when its Deployment is created new. Verified the same day with one `stacie-steam` session and no Joey session: `nvidia-smi` showed index 1 (`03:00.0`) at 36 % load, 7,180 MiB and one encoder session at 60 FPS, and index 0 at 4 MiB with none; of the NVIDIA nodes the app container had only `/dev/nvidia0`, `card2` and `renderD130`; `vulkaninfo` listed one RTX 5090; the kernel error count stayed at 45. Both Steam sessions then ran at once from 17:42 to 17:45 UTC: DCGM showed GPU 0 with Joey's game (27-31 % load, up to 7,613 MiB, encoder load 6 %) and GPU 1 with Stacie's (31-33 % load, up to 7,885 MiB, encoder load 5 %), both streams ran at 60 FPS, and the kernel logged no new import error. Set for Stacie only. Joey's `steam` keeps `"false"`: his session is on the slot-1 card already, and with the pin his app container would hold only a card that is not the last GPU, where NVENC or NVDEC use inside that container can fail (next bullet; NVIDIA/nvidia-container-toolkit#1249 says "on all but the last GPU"). Test a Joey session before turning it on.
- **Privileged Wolf sidecar (NVENC on a multi-GPU host)** - `libnvidia-encode` opens an encode session by asking the Resource Manager for the attached GPU IDs (all host GPUs, even in a 1-GPU container) and then opening each `/dev/nvidiaN` for peer init. With only the allocated card's node injected it returns `NV_ENC_ERR_UNSUPPORTED_DEVICE`, GStreamer logs `nvh265encoder ... Failed to open session` at plugin load, nvcodec registers no encoders, and Wolf silently falls back to software x264/x265 at full stream resolution (driver regression since 570.x, present on 595.71.05; NVIDIA/nvidia-container-toolkit#1249, NVIDIA/k8s-device-plugin#1282). Reproduced with a raw `nvEncOpenEncodeSessionEx` from the wolf image: unprivileged + 1 GPU fails, privileged + 1 GPU registers `nvh264enc`/`nvh265enc`/`nvav1enc`. `sidecarPolicies.wolf.securityContext.privileged: true` in `user.yaml` is the workaround; revisit when the Talos nvidia extension ships a driver with the RM fix (NVIDIA points at 610.x) or by adding an LD_PRELOAD attached-IDs filter to the `shrinedogg/wolf` image.
- **Per-session input isolation / no in-container udevd** - session pods get a pod-private emptyDir at `/dev/input`; the wolf-agent (root + `MKNOD`) creates nodes only for this session's wolf devices (sysfs-resolved major/minor from the per-session `PlugDevice` events) and writes their udev db entries + netlink events. The previous design mounted the host `/dev/input` and ran in-container `systemd-udevd` + `udevadm trigger`: uinput pads are kernel-global with no session identity, so each session enumerated every other session's wolf pads and Steam Input pads (duplicate controllers, cross-input), and the trigger replayed host-wide sysfs back into the pod. Steam Input's own emulated pads are kernel-global **with no creator identity in their uevents** (verified live: joey's new pad's uevent reached stacie's udevd monitor), so they can never be scoped per session — they get no node by design, and games must read the wolf pad directly: set the game's controller override to **Disable Steam Input** (BPM: game > gear icon > Controller Options), or the game sees no controller (menus still work, since BPM reads the wolf pad).
- **Focus guard (Sway only, currently dormant)** - a small Python/Xlib watcher (`focus-guard.py`) in the Steam container. Steam's `steamwebhelper` maps an invisible, class-less notification popup that steals X input focus from the running game; Gamescope pins focus to the game (so the guard is unnecessary under the current Gamescope config), but Sway honors the grab, breaking keyboard + Steam Input routing. The guard returns focus to the viewable `steam_app_*` window whenever an unnamed/class-less window holds it (legitimate Big Picture focus changes are left alone). It is gated on `if [ "$RUN_SWAY" = "true" ]`, so under Gamescope the script is written but never launched.
- **PulseAudio device names** - the Steam app deliberately does **not** export `PULSE_SINK`/`PULSE_SOURCE`. The image has no `pactl`, so the upstream lookup exported empty/bogus names; libpulse treats a set-but-invalid device as an explicit request and fails the stream (silent Steam) instead of falling back to Wolf's default virtual sink.
- **No `NVIDIA_DRIVER_CAPABILITIES` on the app container** - the operator already appends `NVIDIA_DRIVER_CAPABILITIES=all` to the app container (`session.go`); re-declaring it makes the server-side-apply patch invalid (duplicate map key) so the Deployment is never created and the reaper kills the session after 60s. (Same failure class as the root-entrypoint `PUID` note above.)
- **DLSS / NVAPI under Proton** - DLSS needs two things on Talos. (1) The `nonfree-kmod-nvidia` extension strips the NVIDIA "wine" NGX bridge DLLs (`nvngx.dll` / `_nvngx.dll`), so an `nvngx-bridge` initContainer extracts them from the matching driver `.run` and caches them on the `nvngx-cache` host-path PVC (downloaded at most once); Proton copies them into each prefix's `system32` when `PROTON_ENABLE_NVAPI=1`. (2) DLSS is gated behind NVAPI, so `PROTON_ENABLE_NVAPI=1` + `DXVK_ENABLE_NVAPI=1` are set on the Steam container, otherwise the in-game DLSS toggle stays greyed out despite the RTX GPU.

## Core Components Detail

### Networking Stack

Both clusters run **Cilium** as the CNI (replaces kube-proxy) and **Gateway API** with **AgentGateway** (OCI HelmRelease, charts pinned to a verified build), but they advertise service VIPs differently:

- **`cluster1` (on-prem workloads)** - Cilium **BGP** peers with the UDM router (local ASN 64564 <-> peer 64563 at `192.168.1.1`), advertising the `192.168.6.6-254` pool (off-subnet from the nodes on `192.168.2.0/24`, so VIPs route via the UDM).
- **`cluster0` (on-prem management)** - single-node, so it uses a Cilium **L2 announcement** policy with a single-IP pool (`192.168.2.31/32`), shared across `cluster0-gateway` and `omni-siderolink` via the `cluster0-edge` sharing key.

`cluster1` split-horizon DNS:
- **k8s-gateway** - authoritative for `*.biggs.dog` (LB `192.168.6.6`, ClusterIP `10.101.183.97`, 2 replicas); resolves internal gateway VIPs in-cluster and external gateway VIPs for LAN clients.
- **CoreDNS** (Talos-managed `kube-dns`) conditionally forwards `biggs.dog` queries to k8s-gateway's ClusterIP (`10.101.183.97`) instead of Cloudflare, keeping pod traffic in-cluster.
- **lan-dns** - LAN CoreDNS resolver (LB `192.168.6.16`) forwards `biggs.dog` -> k8s-gateway and everything else -> NextDNS over DoT (`tls://45.90.28.0`, `tls://45.90.30.0`).

`cluster0` ingress is `cluster0-gateway` (`networking` namespace) with HTTPS listeners for `omni.biggs.dog`, `dex.biggs.dog`, and `factory.biggs.dog`, each backed by a per-host cert issued in the `networking` namespace (Gateway API resolves name-only `certificateRefs` to the gateway's own namespace) via the `letsencrypt-prod` ClusterIssuer (DNS-01/Cloudflare). Omni re-encrypts to its pod cert over HTTPS.

**k8s-gateway fallthrough:** `cluster1`'s k8s-gateway has **fallthrough enabled** with NextDNS resolvers (`45.90.28.232` / `45.90.30.232`) so unknown `biggs.dog` names resolve to public DNS. Before fallthrough, both `k8s-gateway` and `lan-dns` carry a `hosts` block mapping `omni.biggs.dog`, `dex.biggs.dog`, and `factory.biggs.dog` to `192.168.2.31` locally: public DNS for these is Cloudflare-proxied, and the Cloudflare edge answers gRPC with a 403 challenge page that breaks omnictl and Omni-proxied kubeconfigs from the LAN. The chart 4.x Corefile is configured as `servers` blocks in the HelmRelease; the `biggs.dog.` block's `forward` plugin points at the NextDNS resolvers instead of the chart-default `forward . /etc/resolv.conf`, which loops: k8s-gateway -> `/etc/resolv.conf` -> in-cluster CoreDNS -> k8s-gateway again (CoreDNS conditionally forwards `biggs.dog` to k8s-gateway's ClusterIP), resulting in SERVFAIL. The health/ready/prometheus plugins remain for the chart's liveness/readiness probes and metrics scraping.

**Omni BackendTLSPolicy** - Omni serves its own HTTPS (the omni binary runs with `--cert/--key` on `:443` with a Let's Encrypt cert for `omni.biggs.dog`). The cluster0-gateway terminates client TLS at the omni-https listener, then must re-encrypt to omni-ui over HTTPS. The HTTPRoute annotation `agentgateway.dev/backend-protocol: "HTTPS"` declares that intent, but agentgateway only actually speaks TLS to the backend when a `BackendTLSPolicy` tells it what hostname/SNI to use and what CA to trust. Without this policy, agentgateway sent plain HTTP to omni-ui:443 -> omni's TLS server rejected it (`Client sent an HTTP request to an HTTPS server`). The policy uses `wellKnownCACertificates: System` (trusts the public CA that signed omni's Let's Encrypt cert - ISRG Root X1) and `hostname: omni.biggs.dog`.

### Storage Layers

- **Rook-Ceph** - distributed block storage (`ceph-block` StorageClass, pool `ceph-blockpool` size 3) on four OSDs, one Micron 7450 960 GB NVMe per worker. Rook Ceph no longer deploys CSI itself: the `Driver`/`OperatorConfig` CRs for the ceph-csi-operator live in `rook-ceph/csi-rbac/drivers.yaml` next to the driver RBAC; without them no provisioner or nodeplugin runs. OSD devices are named by `/dev/disk/by-id/nvme-Micron_7450_..._<serial>`, never `/dev/nvmeXn1` (see Storage pitfalls). Cluster fsid `37a406cf-68c2-4131-96e7-f7b7c050b2c4` survived the 2026-09-07 rebuild via the mon-store adoption procedure in `.omni/cluster1/` (plan `2026-09-07_000000-cluster1-rebuild-selfhosted-omni-ceph-preserved`).
- **OpenEBS** - local container-attached storage (ZFS and local disk via localpv host-path provisioner on both clusters).
- **Volsync** - bidirectional backup and replication of PVs to Backblaze B2. Cache PVCs pinned to `ceph-block`.
- **Snapshot Controller** - CSI volume snapshots.
- **NFS CSI** - NFS provisioner for shared namespaces.
- **ZFS** - volume management on nodes with ZFS pools.

### Database and Caching

- **CNPG** - PostgreSQL operator managing in-cluster Postgres clusters (used by Pocket ID, kagent, nogon, and others; PG18 minimal Trixie image catalog).
- **Barman Cloud** - CNPG plugin for backup/recovery to object storage.
- **Dragonfly** - Redis-compatible in-memory store (used by OAuth2 Proxy for session storage and other services).

### Security Model

Secrets follow a three-tier model:

1. **SOPS + age** - Git-encrypted secrets (the four `onepassword-connect-*.yaml` files under `clusters/*/kubernetes/apps/external-secrets/`, holding the 1Password Connect credentials and API token). Cilium policies and app defaults are plain YAML, not SOPS-encrypted.
2. **External Secrets + 1Password** - Runtime secrets synced from 1Password vaults (External Secrets with the 1Password Connect chart).
3. **cert-manager** - Automatic certificate issuance and renewal (ACME Let's Encrypt, CA issuer for self-signed).

### Mindwtr (Notes App)

Mindwtr (`mindwtr` namespace) is a self-hosted, offline-capable notes PWA (`mindwtr-app`, static nginx build) paired with a sync/REST server (`mindwtr-cloud`) that stores a single JSON store + attachments on an RWO PVC (`strategy: Recreate`, since only one writer can hold the store). Both are fronted by a single `mindwtr.biggs.dog` HTTPRoute on the LAN-only `internal-biggs-dog` gateway, path-split three ways:

- `/health` and `/v1` route straight to `mindwtr-cloud` and are **bearer-token only** (`MINDWTR_CLOUD_AUTH_TOKENS`, from the `mindwtr-cloud-auth` ExternalSecret); upstream Mindwtr's mobile/desktop/CLI clients cannot complete an interactive OIDC login, so this path deliberately bypasses SSO.
- `/` (the PWA, named rule `pwa`) is fronted by a Pocket-ID-backed `AgentgatewayPolicy` (`mindwtr-forward-auth`) that targets the HTTPRoute by `sectionName: pwa`, so only the browser path gets the shared `.biggs.dog` oauth2-proxy cookie SSO; the API rules are untouched.

`mindwtr-cloud` trusts `X-Forwarded-For` from the pod CIDR (`MINDWTR_CLOUD_TRUST_PROXY_HEADERS`/`_TRUSTED_PROXY_IPS`) since agentgateway is the only ingress path under Cilium default-deny, so its auth-failure rate limiter sees real client IPs instead of bucketing everything against the gateway address.

### Network Policies and Cilium Configuration

The cluster enforces least-privilege **CiliumNetworkPolicy** across all namespaces. Policies are split into two independent Flux Kustomizations:

- **`network-policies-apps`** - application namespaces (auth, biggs, dragonfly, dreamcast, games, livekit, matrix, media, mindwtr, renovate on cluster1; auth, omni on cluster0). Can be updated with confidence.
- **`network-policies-infra`** - infrastructure namespaces (networking, ai-system, cnpg-system, observability, rook-ceph, kube-system on cluster1; capi, cert-manager, external-secrets, flux-system, networking on cluster0). Can be suspended independently with `flux suspend kustomization network-policies-infra` if edge or control plane regresses.

This two-tier approach allows staged rollouts and rapid rollback without affecting application policies.

**Key Cilium policy conventions** (each is documented inline in the policy files):

- **Default-deny is implicit.** Cilium rejects an empty deny-all (`ingress: [] / egress: []` -> `VALID: False`), so there is no standalone deny-all policy. Every namespace's `allow-*` policies select `endpointSelector: {}`, which puts all pods into default-deny for any traffic not explicitly allowed.
- **L7 DNS on every `allow-egress-dns`.** A bare L3/L4 DNS allow lets Go resolvers' rapid parallel A/AAAA replies miss the egress conntrack entry and get dropped as new ingress. Routing DNS through the Cilium DNS proxy (`rules.dns: matchPattern "*"`) fixes that and enables `toFQDNs` (used for GitHub, the OIDC issuer, Backblaze B2, etc.).
- **ClusterIP service return paths.** With `bpf-lb` + default-deny ingress, replies from a ClusterIP service (e.g. CNPG `-rw` Postgres) arrive reverse-NAT'd from the service VIP and miss conntrack, so DB clients carry an explicit `allow-ingress-from-postgres` return-path rule.
- **Gateway data planes** are selected by `gateway.networking.k8s.io/gateway-class-name: agentgateway` (one Deployment per Gateway, e.g. `wildcard-biggs-dog`) - distinct from the control-plane `agentgateway` pod - so `*.biggs.dog` ingress and backend forwarding are authorized.
- **Internet pulls hide behind caches.** Default-deny egress silently breaks anything that reaches out only occasionally; e.g. vLLM downloads a new model from Hugging Face but loads already-cached ones from its PVC, so blocked egress only surfaces on a model swap. Such components (`allow-egress-vllm-huggingface`, renovate's `allow-egress-https`, volsync->Backblaze B2) carry an explicit egress allow, scoped to the pod and kept broad on `:443` where the upstream uses rotating CDN/Xet hosts with no stable FQDN set.

### Identity and SSO Details

The two clusters run different identity stacks (a deliberate split: the management cluster needs an always-on IdP reachable before any on-prem dependency is up; the workload cluster uses the passkey-first stack for its apps).

**Dex** (`cluster0`, `dex.biggs.dog`) - root OIDC IdP for the management plane:
- `ghcr.io/dexidp/dex` (tag renovate-tracked), stateless (`storage.type: memory`, single replica; tokens do not survive restarts, fine for interactive logins).
- `enablePasswordDB: true` with a static admin user; clients/secrets templated into the config from 1Password.
- Static clients: `omni` (Omni OIDC login), `image-factory` (Image Factory UI).
- **Omni's OIDC callback** - the actual callback path is `/oidc/consume` (not `/Callback` or `/callback`).
- **Image Factory** - the Image Factory UI at `factory.biggs.dog` uses an `oauth2-proxy` authenticated against Dex. The proxy upstreams to `image-factory.omni.svc.cluster.local:8080`. The HTTPRoute path-splits: API paths go directly to image-factory, UI paths (`/` and `/oauth2/*`) go through the proxy.
- `connectors: []` - Dex is the root IdP here, not a federator in front of Pocket ID.

**Pocket ID** (`cluster1`, `id.biggs.dog`) - passkey-first OIDC for workload apps:
- Passkey-first OIDC provider (FIDO2 WebAuthn; image tag renovate-tracked).
- Postgres backend via CNPG (user database, secret storage).
- File uploads stored in the same database.

**OAuth2 Proxy** (`cluster1`, `auth.biggs.dog`):
- OIDC client to Pocket ID (image and chart tags renovate-tracked).
- Provides forward-auth for browser apps (agentgateway `AgentgatewayPolicy` with `traffic.extAuth`).
- Uses **Dragonfly (Redis)** for session storage (small session ticket instead of large cookie).
- Protected apps attach a `ReferenceGrant` to reach the OAuth2 Proxy service in the `auth` namespace.

**Protected apps (`cluster1`):**
- Rook-Ceph dashboard
- Bookboss
- kagent UI
- Mindwtr PWA (browser rule only, targeted by `sectionName`; the `/v1` sync + REST API rules stay bearer-token-only - see [Mindwtr](#mindwtr-notes-app))

**Native OIDC apps (`cluster1`):**
- Grafana (direct Pocket ID client, no forward-auth needed)

### Observability Stack

- **VictoriaMetrics** - metrics storage (`victoria-metrics-k8s-stack`).
- **VictoriaLogs** - log aggregation and storage (single + collector charts).
- **Grafana Operator** - Grafana deployment and dashboard management (dashboards stored as CRDs).

The DCGM exporter (NVIDIA GPU metrics) feeds into VictoriaMetrics, and the `gpu-arbiter-operator` queries it via the VictoriaMetrics HTTP API.

### System and Hardware

- **NFD** (Node Feature Discovery) - detects hardware capabilities (GPU models, CPU flags, etc.) and labels nodes.
- **Intel GPU Plugin** - enables Intel iGPU device plugin for media transcoding on worker nodes.
- **NVIDIA GPU Operator** - device plugin with time-slicing (driver and toolkit provided by Talos system extensions).
- **Omni (Sidero)** - run in-cluster on `cluster0` (`apps/omni/`, the `ghcr.io/siderolabs/omni` image) as the full Talos management plane (UI at `omni.biggs.dog`, machine API `:8090`, event sink `:8091`, K8s proxy `:8100`, Siderolink WireGuard `:50180/udp` advertised at `192.168.2.31:50180`). Sole manager of `cluster1` (the hosted Sidero SaaS Omni is retired). Node join is via the generic ISO from `factory.biggs.dog` (control-01 needs the `control-01-bond` media preset because its switch ports are a static LACP aggregate). Machine template: `.omni/cluster1/self-hosted/` (git-ignored, `omnictl cluster template sync -f cluster-template.yaml`); per-machine patches: tracked under `omni/cluster1/configpatches/` (not Flux-reconciled). Hardware template tracks `nv-01`'s dual RTX 5090 topology (ASRock X870E Taichi Lite x8/x8 bifurcation, ASUS TUF in slot 1, Zotac AMP Extreme Infinity upright in slot 2 via 900mm riser, Lian Li O11D EVO XL, 1600W PSU). LAN clients must resolve `omni.biggs.dog` to `192.168.2.31`: both `k8s-gateway` and `lan-dns` carry a `hosts` block for edge names because the Cloudflare-proxied public answer 403s gRPC. Runs privileged with `/dev/net/tun`; double-TLS via `BackendTLSPolicy`. Backed by embedded etcd + SQLite PVCs on OpenEBS; OIDC login via Dex.
- **Talos Image Factory** - builds and signs custom Talos Linux images with cosign (the `ghcr.io/siderolabs/image-factory` image). Stateless HTTP service on `:8080` behind an `oauth2-proxy` authenticated against Dex at `factory.biggs.dog`. Durable state lives in a registry PVC. cosign signing key and public key are mounted as Secrets. Rate-limit policy and an embedded OCI registry (`registry-deployment`) are also deployed.
- **Cluster API (CAPI) on `cluster0`** - the CAPI operator, core CAPI, CABPT, CACPPT, and CAPT (Tinkerbell) manage the management node. Manifests live in `clusters/cluster0/capi/`.
- **`nv-01` Dual-GPU Node Hardware** - AMD Ryzen 7 7800X3D (8C / 16T), 64 GB DDR5 RAM, dual NVIDIA GeForce RTX 5090 dGPUs (ASUS TUF in PCIe slot 1 + Zotac AMP Extreme Infinity upright in PCIe slot 2 via 900mm riser, 64 GB total GDDR7 VRAM), ASRock X870E Taichi Lite motherboard (PCIe 5.0 x8/x8 bifurcation), Lian Li O11D EVO XL chassis, 1600W PSU, Samsung 9100 PRO 1TB install disk, Realtek RTL8126 5GbE NIC (`enp9s0`), and Sidero Talos kernel-signed open GPU modules.
- **Per-machine Omni `ConfigPatch`es** - node-level config lives in Omni as per-machine `ConfigPatch`es (each node carries a `10-<machine-id>` user patch: hostname, NIC rings, node-specific tweaks). Version-controlled copies live under `omni/cluster1/configpatches/` (one file per ConfigPatch, outside the Flux tree); `.omni/cluster1/self-hosted/` stays git-ignored for the cluster template only. Inspect/apply with `omnictl` (`omnictl get configpatch`, `omnictl apply -f ...`). CoreDNS is configured cluster-wide via the `coredns-custom` inline-manifest patch (scoped to the cluster, not per node). When setting an explicit `HostnameConfig.hostname` on a directly-scaled node, also `$patch: delete` the default `auto` field, or Talos rejects the config (`'auto' and 'hostname' cannot be set at the same time`).

### Automation

- **Renovate** - automated dependency updates for HelmRelease chart versions and container images referenced in Kubernetes manifests (the `ghcr.io/mend/renovate-ce` image). Configured in `renovate.json`.

## AI and Agents Architecture

The `ai-system` namespace runs a fully local, GPU-accelerated agentic-ops stack. The vLLM and kagent infrastructure is shared; agent-specific configs are in [`.rules`](.rules).

### vLLM Deployment

- **Model**: [`RadixArk/Qwen4-35B-A3B-NVFP4`](https://huggingface.co/RadixArk/Qwen4-35B-A3B-NVFP4) (served as `biggs.dog-ai`) - a third-party NVIDIA Model Optimizer quant of the **Qwen4-35B-A3B MoE** (`Qwen4MoeForConditionalGeneration`, ~3B active per token: 40 layers, 30 Gated DeltaNet + 10 Qwen Sparse Attention, 256 routed experts per layer top-8). Routed experts at NVFP4 W4A4 (group 16), the 20B n-gram (PLE) table at FP8, everything else BF16 byte-for-byte. 11 safetensors shards, 46.9 GB (43.64 GiB); 25.1 GiB (~26.9 GB) of loaded weights stay on the GPUs, measured: 12.55 GiB per card, about 1.4 GB above the ~25.5 GB (~23.7 GiB) of raw tensor bytes. The 19.07 GiB n-gram table stays in the checkpoint files on the PVC (`--engram-config '{"disk_offload": true}'`). No KV cache scales ship with this checkpoint. Native window 1,048,576 tokens; **1M context** served (`--max-model-len=1048576`, raised from 262144 in 2026-12).
- **Image**: `docker.io/vllm/vllm-openai:qwen4`, digest-pinned in the manifest. It is an UNRELEASED Qwen4 build (CUDA 13.2, built 2026-12-03 from a vLLM commit that is not published upstream): as of 2026-12-05 no numbered vLLM release (latest `v0.34.0`) can serve `Qwen4MoeForConditionalGeneration` or parse its tool calls. Renovate cannot bump a non-release tag; move to the first numbered release that ships Qwen4 support.
- **GPU**: Tensor-parallel 2 across BOTH of `nv-01`'s RTX 5090s: 12.55 GiB of weights per card (measured on the first boot); the n-gram table is read from disk. The weights do not fit one card, so TP=2 is required, not just for KV. The CDI device plugin injects only the allocated card and ignores a pod-level `NVIDIA_VISIBLE_DEVICES=all`, so the pod requests 5 of the 8 time-sliced `nvidia.com/gpu` replicas to pigeonhole across both cards (verified 2026-09-09 with throwaway pods).
- **Scaling**: Idle = 1 replica; gaming session = 0 replicas (managed by `gpu-arbiter-operator`).
- **API**: OpenAI-compatible (`/v1/chat/completions`, etc.) at `http://vllm.ai-system.svc:8000`.
- **Benchmark**: the vLLM endpoint is benchmarked from `cluster0` by the NVIDIA AIPerf operator — an `AIPerfJob` CR in the `aiperf` namespace drives a JobSet (controller + worker pods) against `https://vllm.biggs.dog/v1` (internal gateway VIP `192.168.6.15`), model `biggs.dog-ai`, concurrency capped at the `--max-num-seqs` 16. The operator (`aiperf-system`) and JobSet (`jobset-system`) live on `cluster0`; GitOps in `clusters/cluster0/kubernetes/apps/{aiperf-operator,jobset,aiperf}`.

### vLLM Configuration and Performance

**Context window**: Qwen4-35B-A3B's native max is 1,048,576, and it is served at that window since 2026-12 (`--max-model-len=1048576`, PR #991) after being capped at 262,144. The cap existed because the largest observed `exa-agent` session was ~164K tokens and one 1M-token sequence pins ~15.8 GiB of KV (53% of the pool); the pool fits one such sequence, so the full window is now available to a client that sends one long prompt. The KV fit is measured, from the first boot on 2026-12-05 at 262,144: 14.96 GiB of fp8 KV cache per card (29.9 GiB on both), 1,984,035 tokens in the pool as vLLM reported them for that window, 15.8 KiB per token across both cards (7.9 KiB per card), 3.95 GiB per full 262K sequence across both cards versus ~8.5 GiB for the previous 27B dense, and 7.57 concurrent full-length 262K sequences, which is about 1.9 full-length 1M sequences. The `config.json` arithmetic (10 sparse-attention layers, 2 KV heads x 256 head dim) had given 10-11.3 KiB per token; the log line is the number to trust. vLLM v1 hard-fails startup if the pool cannot hold one full sequence; the EngineCore `ValueError` in `kubectl logs -n ai-system <pod> --previous` then states the measured ceiling. Not measured at the 1,048,576 window yet: time to first token on a 1M prompt, output quality at 1M, and preemption under agent fan-out. Through the gateway, a streaming request must produce its first token within 300 s and a non-streaming request must finish within 600 s (details in the manifest comment above the flag).

**Configuration details** (from `clusters/cluster1/kubernetes/apps/ai-system/vllm/app/deployment.yaml`):
- **`--max-model-len 1048576` (1M)** - the model's native window, raised from 262144 in 2026-12 (PR #991). One full-length sequence takes ~15.8 GiB of KV across both cards, 53% of the pool.
- **`--tensor-parallel-size 2`** - splits the model across both 5090s; PCIe-only (no NVLink, no GeForce P2P), so the allreduce rides host memory via NCCL.
- **`--max-num-seqs 16` / `--max-cudagraph-capture-size 16`** - concurrency cap, unchanged from the 27B dense config. The first boot shows 7.57 full-length 262K sequences fit (about 1.9 full-length 1M sequences), and the old 64-way stall was a prefill problem, so the cap stays until measured under load. The two must stay equal on hybrid Gated-DeltaNet architectures.
- **`--gpu-memory-utilization 0.92`** - ~3 GB free per card; deliberately below the old single-card 0.96 ceiling (0.97 contributed to a node lockup when embeddings also ran on GPU).
- **`--max-num-batched-tokens 8192`** - reduces prefill scheduling rounds for medium tool prompts.
- **`--kv-cache-dtype fp8`**.
- **MTP speculative decoding** - re-enabled 2026-12 with this checkpoint (3 draft tokens, per the upstream recipe): its 31 MTP tensors are BF16, unlike the 4-bit draft head that accepted 0.009% on the previous checkpoint. Measured on this cluster on 2026-12-05, in the first 20 minutes of agent traffic after PR #951: 51.0% of draft tokens accepted (63,397 of 124,320), 1.53 accepted tokens per step, 2.53 tokens per step against 1.0 for plain decode. That passes the gate, so MTP stays on. The gain in tokens/s is not measured (no run without the flag). Near-zero acceptance would mean: remove the flag.
- **Quantization**: auto-detected NVFP4 (modelopt, experts only) from the checkpoint's `quantization_config`; no `--quantization` flag is passed.
- **Tool-call parser**: `--tool-call-parser qwen4` + `--reasoning-parser qwen4` (with `--enable-auto-tool-choice`), rendered by the model repo's native Qwen4 chat encoder.
- **`--language-model-only`** - skips the vision encoder (this model is natively multimodal), preserving VRAM for KV cache.
- `--enable-prefix-caching`; `--trust-remote-code` is load-bearing here: it loads the model repo's Qwen4 tokenizer code.
- **First boot, 2026-12-05 (PR #951)** - 9.1 minutes from container start to the API server, 475 seconds of it loading weights from the PVC. No restart. Backends chosen on the RTX 5090: `FlashInferExperts [w=nvfp4, a=nvfp4]` for the 40 MoE layers, `QWEN4_EXP_QSA_TRITON [kv_cache=fp8]` for the 10 sparse-attention layers, `GDN_ATTN` for the 30 linear-attention layers, and FlashInfer for the GDN prefill kernel and for sampling. Block size 2176 tokens (vLLM's choice for this hybrid layout). FlashInfer all-reduce is off at world size 2. MTP acceptance over the first 20 minutes of agent traffic: 51.0% of draft tokens (63,397 of 124,320), 1.53 accepted tokens per step. Pod memory about 20 minutes into service: 8.61 GiB anon, 0.13 GiB kernel, 27.25 GiB file cache, with `oom_kill 0`. The usage total reads at the limit only because the cache fills it.
- **`--engram-config '{"disk_offload": true}'`** - the n-gram (PLE) table stays in the checkpoint files. The vLLM default keeps it in pinned host memory, which the NVIDIA driver charges to the pod memory limit since 615.71.09; the first boot without this option was OOM-killed at the 36Gi pod limit on 2026-12-05 (PR #949, reverted by #950).
- **`--kv-cache-dtype fp8`**, `--attention-config.indexer_kv_dtype fp8`, `--disable-flashinfer-autotune` (startup speed). The upstream recipe's `--kv-cache-dtype nvfp4` is not usable on RTX 5090 (sm_120): vLLM rejects NVFP4 KV outside compute-capability majors 8, 9 and 10.

**Model right-sizing (history)**:
1. `NeuralNet-Hub/Qwen3.6-27B-NVFP4` (suboptimal `llm-compressor` quant validated only on 48 GB card; util pinned near 0.984, 65K context max, OOM / cache block starvation).
2. `Gemma-4-26B-A4B` (14B on disk, sliding-window attention, 256K context; resolved OOM churn).
3. `nvidia/Qwen3.6-35B-A3B-NVFP4` (35B MoE, ~19B on disk, Mamba-hybrid, served at 131K).
4. `rdtand/Qwen3.6-27B-PrismaSCOUT-Blackwell-NVFP4-BF16-vllm` (27B dense, ~18 GiB resident, 192K context).
5. `unsloth/Qwen3.6-27B-NVFP4` (dense quant with BF16 vision/embeddings, ~23 GiB resident, 177184 ceiling with 5.71 GiB KV).
6. `unsloth/Qwen3.8-27B-NVFP4` (Unsloth Dynamic V3.0, ~19.9 GB disk / ~18 GiB resident on one card, Gated-DeltaNet hybrid attention with only 16 of 64 layers keeping paged KV, 173K context at util 0.96 and 8-way concurrency; weights stay cached on the PVC as the single-card fallback).
7. `Qwen/Qwen3.8-27B-FP8` (previous: official W8A8 FP8, tensor-parallel 2 across both 5090s, full 262K window, 16-way, util 0.92, MTP-2).
8. `minima-ai/mnma_qwen3.8_27b_nvfp4` (2026-11-08 to 2026-12: Minima NVFP4 W4A4 post-training quant of the 27B dense, ~17.5 GiB single safetensors, ~8.75 GiB weights per card, estimated ~31 GiB aggregate fp8 KV pool).
9. `RadixArk/Qwen4-35B-A3B-NVFP4` (current: Qwen4 MoE, 46.9 GB in 11 shards, ~25.5 GB on GPU and the n-gram table read from disk, 1M window since 2026-12 (262K until PR #991), 14.96 GiB KV cache per card, 16-way, util 0.92, MTP-3). The older weights stay cached on the PVC for rollback.

### Embeddings Service

- **Model**: `BAAI/bge-m3` (Infinity embedding server, CPU-only).
- **Deployment**: `michaelf34/infinity:latest-cpu` with PyTorch backend.
- **Port**: 7997 (internal service).
- **API**: OpenAI-compatible `/v1/embeddings` endpoint.
- **Usage**: Backing kagent's long-term vector memory via the `embedding-model` ModelConfig.
- **CPU-only by design**: The dual RTX 5090s on `nv-01` are reserved for LLM inference and game streaming. Running embeddings on CPU avoids unnecessary VRAM reservation and maintains clean separation.

### kagent Agents

All 13 agents are `kind: Agent` CRs (`api.kagent.dev/v1alpha3`) running on the shared golang-adk `Harness`es defined in `kagent/app/harnesses.yaml`, invocable via the kagent MCP server:

**MCP custom agents** (each backed by its own MCP server or static definition):
- `flux-agent` (read-only) - Flux GitOps inspection (custom, `clusters/cluster1/kubernetes/apps/ai-system/flux-mcp/`).
- `vm-agent` - VictoriaMetrics query + TSDB analysis (custom, `clusters/cluster1/kubernetes/apps/ai-system/victoria-metrics-mcp/`).
- `exa-agent` - Web search and research (custom, `clusters/cluster1/kubernetes/apps/ai-system/exa-mcp/`).
- `cilium-debug-agent` - Cilium diagnosis (static, `clusters/cluster1/kubernetes/apps/ai-system/kagent/cilium-agents/`; carries generic `k8s_*` tools).
- `cilium-policy-agent` - Cilium policy authoring (static, `clusters/cluster1/kubernetes/apps/ai-system/kagent/cilium-agents/`; carries generic `k8s_*` tools).
- `codebase-agent` - Structural code intelligence over indexed repos (custom, `clusters/cluster1/kubernetes/apps/ai-system/codebase-memory-mcp/`).
- `mindwtr-agent` - Mindwtr task management (custom, `clusters/cluster1/kubernetes/apps/ai-system/mindwtr-mcp/`).
- `nogon-agent` - personal-history search over the pages you visit and the files you keep, served by the `nogon` app (custom, `clusters/cluster1/kubernetes/apps/ai-system/nogon-mcp/`).

**Cluster-ops agents** (`clusters/cluster1/kubernetes/apps/ai-system/kagent/substrate-agents/`, gVisor-sandboxed via the substrate `WorkerPool`):
- `k8s-agent` - general Kubernetes inspection/troubleshooting.
- `observability-agent` - metrics, dashboards, alerting.
- `promql-agent` - PromQL query generation.
- `helm-agent` - Helm release management.
- `cilium-manager-agent` - Cilium install/config/upgrade.

These five are the former substrate `SandboxAgent`s, ported to plain `Agent` CRs with the 2026-10-10 1.0-line migration (issue #594): the 1.0-line kagent controller materializes agent config into the current ActorTemplate API, which resolves the `ReconcileFailed` state of 2026-09-11 (root cause and history under [Substrate and kagent ActorTemplate env incompatibility](#substrate-and-kagent-actortemplate-env-incompatibility)). The old MCP-listing gap for `SandboxAgent`s (which listed only `v1alpha2.Agent` with `DeploymentReady`) no longer applies: the 1.0-line kagent controller exposes every `Agent` CR, including the gVisor-sandboxed ones, on its MCP/A2A session surface.

### Agent Sandbox and Code Execution

There are two sandboxing mechanisms deployed in `ai-system`:

1. **SIG-Apps `Sandbox` CRD + controller** (`agents.x-k8s.io`, `controller.extensions: true`), which provides isolated, stateful single-pod runtimes for classic `kind: Agent` CRs that opt into `executeCodeBlocks`. All classic agents are configured with code execution enabled.
2. **kagent substrate runtime (ATE / actor runtime)** - a separate control plane for sandboxed code execution via **gVisor**, used by `kind: SandboxAgent` CRs. See [Substrate Runtime](#substrate-runtime) below.

**Two hard requirements**:

1. **Ingress from the kube-apiserver to the conversion webhook (`:9443`) must be allowed.** `ai-system` runs implicit Cilium default-deny ingress (`allow-intra-namespace` selects `endpointSelector: {}`), and the apiserver runs host-network on a remote control-plane node, so it is not covered by Cilium's allow-localhost exemption. Without an explicit allow, every Sandbox conversion the apiserver issues is silently dropped: the controller crash-loops on cache-sync, `kubectl get sandboxes` hangs, and anything creating a `Sandbox` stalls to a 30s timeout. Handled by the `allow-ingress-apiserver-to-sandbox-webhook` CiliumNetworkPolicy in `clusters/cluster1/kubernetes/apps/network-policies/policies/infra/ai-system.yaml` (`fromEntities: [kube-apiserver]` -> `:9443`).
2. **SandboxAgent MCP-listing gap - resolved by the 1.0-line pairing.** Historically, upstream kagent's `MCPHandler.listReadyAgents` listed only `v1alpha2.AgentList` and hard-coded `condition.Reason == "DeploymentReady"`; substrate agents reported `WorkloadReady`, so they were excluded from `list_agents` and `invoke_agent` returned "agent not found or not ready". With the 1.0-line kagent (2026-10-10), those agents are plain `Agent` CRs exposed on the MCP/A2A session surface, so the gap no longer applies.

### Substrate Runtime

The kagent **substrate** (ATE / actor runtime) is deployed in `clusters/cluster1/kubernetes/apps/ai-system/substrate/` (CRDs nested in `substrate/substrate-crds/`) and backs the 5 cluster-ops `Agent` CRs (gVisor-sandboxed actors). It was re-enabled on 2026-10-10 with the substrate-stack migration (issue #594) after the 2026-10-09 teardown; the full layout, B2 snapshot-store details, and history live in `clusters/cluster1/kubernetes/apps/ai-system/substrate/README.md`.
- **Charts**: `substrate` and `substrate-podcert` (OCI, `sources/substrate-oci.yaml` / `sources/substrate-podcert-oci.yaml`) and `substrate-crds` (git-sourced from `kagent-dev/substrate`, `sources/substrate-crds-git.yaml`; the substrate-stack lockstep rule in renovate.json pins the tags in lockstep with kagent).
- **Worker pool**: `kagent-default`, `sandboxClass: gvisor`, gVisor worker image (`ghcr.io/kagent-dev/substrate/ateworker-gvisor`) in the kagent HelmRelease, pinned in lockstep with the substrate control plane.
- **Components**: `ate-controller`, `ate-api-server`, the `atelet` worker DaemonSet (re-pointed at the release-local `api` service, `api.ai-system.svc:443`, instead of the chart's default `ate-system` namespace), and `atenet-router`/atenet egress. Pod identity is mTLS via the `substrate-podcert` podcertificate controller (PodCertificate bundle + servicedns ClusterTrustBundle mounted into kagent when `controller.substrate` is enabled); the old digest-pinned `ateapi` fork with `--client-jwt-jwks-url` is gone.
- **Storage**: Postgres is BYO via CNPG `cnpg-substrate` (the chart no longer bundles Postgres). Snapshots and the gVisor runtime asset live on durable Backblaze B2 (shared `s3.eu-central-003.backblazeb2.com` endpoint, `biggs-dog/substrate/...` prefix); the chart's default in-cluster rustfs store is disabled.
- **Assets**: the gVisor runtime tarball (`s3://biggs-dog/substrate/gvisor.tar.zstd`, seeded once from the 2026-09-02 upstream nightly, pinned by the chart's own sha256) is downloaded by the golden actors from B2 rather than staged in-cluster.

**Drift correction** was part of the 0.0.21-era stack (`driftDetection: {mode: enabled}` on the substrate HelmRelease); it was dropped when the 1.0-line stack landed (commit 284bee80).

### Substrate and kagent ActorTemplate env incompatibility

**Status: resolved.** The 2026-10-10 migration to the 1.0-line kagent + substrate pairing (resolution path (a) below, issue #594) removed this incompatibility: the 1.0-line kagent controller materializes actor config into the current ActorTemplate API, and the five agents are now plain `Agent` CRs that reconcile and run. The root-cause detail below is retained as history.

The 5 `SandboxAgent` CRs were `ACCEPTED=False` (`ReconcileFailed`) from 2026-09-11 until the 2026-10-10 migration. The kagent 0.10.x controller could not create their ActorTemplates:

```
create ActorTemplate ai-system/k8s-agent-...: spec.containers[0].env[3..6].value: Required value
```

Root cause (verified at the Go type level, 2026-10-05):

- kagent 0.10.x (checked 0.10.1/0.10.2/0.10.3, `go/core/pkg/sandboxbackend/substrate/agent_lifecycle.go`) ALWAYS renders secret-backed env entries into ActorTemplates: `KAGENT_CONFIG_JSON`, `KAGENT_AGENT_CARD_JSON`, `KAGENT_SRT_SETTINGS_JSON` via `secretKeyRef`, plus the model API key. Both the Declarative and BYO paths append them; there is no values knob to make them literal.
- substrate removed `valueFrom` from the ActorTemplate API between 0.0.10 and 0.0.15. The v0.0.21 type states "envFrom and valueFrom are not supported" (`pkg/api/v1alpha1/actortemplate_types.go`), and the shipped CRD requires `env[].value` and drops `valueFrom`. Because the removal is in the control-plane types (not just the CRD schema), patching the CRD would not help: unknown fields get pruned and the runtime cannot resolve secrets.
- Therefore no SandboxAgent can be created on any kagent 0.10.x + substrate >= 0.0.15 combination. This cluster's pin (kagent 0.10.2 + substrate 0.0.21, chosen in #485 as the last WorkerPool-compatible pair) sits inside the broken window; the WorkerPool check simply missed the ActorTemplate CRD.

Resolution paths: (a) the planned paired upgrade to kagent 1.0.0 + substrate >= 0.3.0 (#553; renovate substrate-stack pinned `<0.0.22`) - **executed 2026-10-10 as the 1.0-line pairing (issue #594)**, with the static agent fleet ported to `Agent` + `Harness` CRs; (b) downgrade the whole substrate stack to <= 0.0.10 (last valueFrom-capable release; matches the v0.0.10-based ateapi fork), viable but a helm-release wipe/reinstall, not pursued; (c) the MCP-listing gap noted under [Agent Sandbox and Code Execution](#agent-sandbox-and-code-execution) was also closed by the 1.0.0 pairing, which exposes every `Agent` CR on its MCP/A2A session surface.

### Long-Term Memory

kagent is configured with vectorized memory backed by CNPG Postgres + pgvector, using the `embeddings` service for vector embeddings. Per-agent memory is disabled on `flux-agent` because its large tool schemas push context towards saturation. All other classic agents have memory enabled. `exa-agent` sets `context.compaction` at 80K tokens and pairs with the vLLM context window (1,048,576 since PR #991) to absorb large search results without overflow.

### MCP Servers

- **Flux Operator MCP** (`flux-agent`) - read-only inspection of `FluxInstance`, sources, Kustomizations, HelmReleases, ResourceSets.
- **VictoriaMetrics MCP** (`vm-agent`) - PromQL/MetricsQL queries, alerting rules, TSDB cardinality analysis, embedded VM docs.
- **Exa MCP** (`exa-agent`) - Web search, code discovery, company research.
- **codebase-memory-mcp** (`codebase-agent`) - code intelligence over indexed repos (tree-sitter -> SQLite knowledge graph + bundled semantic search; 15 tools). Wrapped in `mcp-proxy` bridge with git-sync native sidecar.
- **mindwtr-mcp** (`mindwtr-agent`) - GTD task management against the Mindwtr SQLite database.
- **Nogon MCP** (`nogon-agent`) - personal-history search against the Nogon index (pages you visited + files you keep, via the `nogon` app's access-token-gated MCP endpoint).
- **Grafana MCP** (`observability-agent`) - the `grafana-mcp` static app (dashboards, metrics, on-call) backing the `RemoteMCPServer`; restored as a static app after the 1.0-line kagent chart dropped the grafana-mcp subchart (PR #888), token from the `kagent-grafana-mcp-token` ExternalSecret.
- **Kubernetes API** (all agents) - native k8s API via controller-runtime client.

### MCP Exposure and Routing

The MCP endpoint is the `kagent-mcp` HTTPRoute (`https://mcp.biggs.dog/mcp`) on the internal gateway `internal-biggs-dog` (VIP `192.168.6.15`). k8s-gateway split-horizon resolves `mcp.biggs.dog` to `.6.15` for LAN/VPN clients; TLS terminates at the gateway with the wildcard cert. WAN clients hitting the public gateway get a 404 (no route).

The kagent actor routes (model-actors, model-actors-glm, model-actors-vllm) remain on the legacy agentgateway data plane (`internal-biggs-dog`) and are served WITHOUT authentication while the ExternalSecret `model-api-keys` is not SecretSynced: the legacy controller drops the `AgentgatewayPolicy` from xDS instead of failing closed (fail-open, issue #704). The client-facing model routes (minimax, mistral, glm) now run on the 1.x canary Gateway `agentgateway1x-canary`, which carries the upstream fix (agentgateway#1245) and fails closed, so the fail-open warning no longer applies to them. Guard before assuming an actor route is closed: `kubectl -n ai-system get externalsecret model-api-keys` (must be READY/SecretSynced) and the policy `Attached` condition (`kubectl -n ai-system get agentgatewaypolicy`), because the `agentgateway-ai` Flux Kustomization's `wait: true` does not gate on this (AgentgatewayPolicy has no Ready condition and is not health-checked).

## Cluster Bootstrapping

Each cluster bootstraps via its own **Flux Operator** syncing from `https://github.com/shrinedogg/biggs.dog.git` (main branch).

- `cluster0` bootstraps via `knr-bootstrap local-talos` using `bootstrap.toml`, syncing `clusters/cluster0/capi` initially, then widening to `clusters/cluster0`.
- `cluster1` is managed by self-hosted Omni on `cluster0` and syncs `clusters/cluster1`.

On each cluster, Flux reconciles:
1. **FluxInstance** (Flux system components).
2. **Sources** (GitRepository, HelmRepository, OCIRepository).
3. **Kustomizations** and **HelmReleases** (ordered via `dependsOn`).

Flux pruning is currently disabled on both root syncs as a migration safety measure. Secrets are decrypted by SOPS (age key) before Flux applies them.

## Dependency Update Workflow

Renovate scans the repo for:
- `HelmRelease` chart versions (with source URLs).
- Container image tags referenced in Kubernetes manifests.
- `renovate.json` config (grouping, scheduling, etc.).

On a match, Renovate opens a PR with updated versions. Once merged, Flux reconciles automatically.

## Common Pitfalls and Lessons Learned

### GPU Scaling

- **Do not use JSON merge patch for zero-valued fields** - `omitempty` drops zero values, so status fields like `gamePods: 0` will not persist. Use `Status().Update()` for authoritative writes.
- **Use the `deployments/scale` subresource** - cleaner than a full deployment patch, matches RBAC grants, and avoids null-value bugs.
- **vLLM Deployment intentionally omits `spec.replicas`** - defaults to 1, so Flux does not fight the arbiter over the count.

### Fenrir and Games on Whales

- **Labels on pod templates do not survive** - Fenrir strips `metadata.labels` from App CR templates. Live pods get labels from Fenrir's generated selectors, not the CR.
- **Cold start latency** - image pulls + Wolf boot + agent readiness can exceed 25s, so moonlight-proxy timeout needed to be raised to 120s.
- **Controller retries** - direwolf-operator was stalling on reconcile retries; the fork adds automatic retries and prunes stale session entries.

### Networking

- **CoreDNS patching for split-horizon DNS** - hairpinning traffic out through the external gateway wastes bandwidth. Patching CoreDNS to forward `biggs.dog` queries to k8s-gateway keeps pods in-cluster.
- **CiliumNetworkPolicy learning curve** - start with permissive policies and tighten incrementally. Two-tier (apps + infra) allows staged rollouts.
- **Talos CoreDNS label is `coredns`, not `kube-dns`** - all `allow-egress-dns` policies initially targeted `k8s:k8s-app: kube-dns`, but Talos deploys CoreDNS with `k8s-app=coredns`. This dropped every namespace's DNS under default-deny. Fix: use `k8s-app: coredns` in policy selectors.
- **Cilium webhook ports** - cert-manager and external-secrets webhook Services map `:443` to container port `:10250`. Cilium's kube-proxy replacement delivers traffic on the container port, so CNP ingress rules must allow `:10250`, not `:443`. Diagnosed via `cilium service list`.
- **External-secrets cert-controller** - the cert-controller pod (`app.kubernetes.io/name=external-secrets-cert-controller`) manages ValidatingWebhookConfigurations and needs API server access. A narrow endpointSelector only matched the main controller pod, leaving the cert-controller blocked and crash-looping. Use `{}` endpointSelector to cover all external-secrets pods.
- **k8s-gateway ClusterIP pinning** - pinned to `10.101.183.97`. ClusterIP is immutable once assigned.
- **Cross-cluster edge names resolution** - LAN clients resolving `omni.biggs.dog`, `dex.biggs.dog`, and `factory.biggs.dog` need `hosts` blocks in `k8s-gateway` and `lan-dns` pointing to `192.168.2.31`, otherwise Cloudflare's edge returns a 403 challenge page that breaks gRPC.

### Observability

- **DCGM metrics lag** - free VRAM reports ~30s behind actual consumption. `gpu-arbiter-operator` gates on vLLM down first, then VRAM as a secondary signal.
- **VictoriaMetrics cardinality** - high cardinality metrics can inflate storage and query times. Use recording rules and aggregation.
- **VMSingle cannot run 2 replicas on one PVC** - `vmsingle`'s local storage takes an exclusive `flock` on its data directory, so a second replica sharing the same PVC fails to start. Pinned `replicaCount: 1`, raised memory limit to 8Gi, and set `useDefaultResources: false`.

### Media and Transcoding

- **Co-locate two GPU-transcode pods on one node and one starves** - media transcode servers pin to the Intel-iGPU `nodeSelector` (`intel.feature.node.kubernetes.io/gpu: "true"`), so with more than one Intel-GPU-capable node they can land on the same host and contend for the same iGPU. Enforce separation with `podAntiAffinity` on each toward the other's `app` label.

### Storage

- **Never address NVMe drives by `/dev/nvmeXn1` in anything persistent.** Enumeration order is not stable across reboots on two-drive workers: on 2026-09-07 worker-04 came up with `nvme0n1`/`nvme1n1` swapped, Talos installed onto the Ceph OSD (osd.1 wiped; size-3 pool kept data), and Rook then built a 256 GB osd.4 on the OS drive it found empty. Talos `install.diskSelector.serial`/`wwid` in the Omni template and `/dev/disk/by-id/nvme-<model>_<serial>` in Rook `storage.nodes[].devices` list are the only safe forms. Serials come from `talosctl get disks -o yaml`.
- **Omni cannot move Talos to a different disk on an installed machine.** Remove/re-add only re-runs the install onto the disk that already carries Talos, and `omnictl machine install` refuses machines that belong to a cluster. A real disk change needs: zap both drives from a privileged pod (`wipefs -a`, `sgdisk --zap-all`, zero the first and last 100 MB; the running system keeps its in-memory partition table), remove the machine from the template so Omni reboots it, let it boot the USB ISO into maintenance, then re-add. If Omni still does not install, its `ClusterMachineConfigStatus` holds a stale `prerebootbootid`; removing and re-adding the machine destroys that object and the clean-install path honours `diskSelector`.
- **Restored PVCs and Flux server-side apply.** Objects recreated with `kubectl apply` are owned by `kubectl-client-side-apply`; Flux's first SSA migrates those fields and then removes anything not in git, including `spec.volumeName`, which is immutable, so the Kustomization fails with `spec is immutable after creation`. Fix: `kubectl apply --server-side --field-manager=<other> --force-conflicts` of a manifest containing only `spec.volumeName`, so a second manager owns the field and Flux leaves it alone.
- **Rook mon-store adoption checklist.** Fresh Rook up with `mon.count: 1`, confirm new fsid and zero OSDs (prepare jobs must skip the drives as `ceph_bluestore`), stop operator + mon/mgr, replace `mon-a/data` with the captured store, keyring = the new `[mon.]` section, `monmaptool` to a single member at the mon's host IP, fsid patched into `secret/rook-ceph-mon`, `auth * required = none` via `rook-config-override` for first boot, operator back on. Re-enabling cephx needs the old `client.admin` key (from captured `ceph auth ls`) to `auth import` Rook's new `mon.`/`client.admin` keys, because the adopted store still holds the old auth database.

### Flux

- **Removing an app from git orphans its Kustomization CR while the root sync has prune disabled.** The FluxInstance (`clusters/cluster1/flux-system/flux-operator/app/flux-instance.yaml`) patches the generated root sync Kustomization to `spec.prune: false` as a migration-safety measure (re-enable once the cluster0->cluster1 split is complete). App Kustomization CRs are applied directly from git by that root sync, so deleting an `apps/<ns>/<app>/` tree does not garbage-collect the `<app>` Kustomization CR. The orphan fails "kustomization path not found" every 3m (retryInterval 1m) during fetch/build, before any apply or prune runs, so its inventory is untouched and the namespace, pods, secrets and routes stay on the cluster. Teardown: `kubectl -n flux-system delete kustomization <app>`; the CR's finalizer (deletionPolicy default MirrorPrune with `prune: true`) then GCs the inventory. The Namespace is itself in the inventory, so the cascade deletes everything inside it, including PVCs annotated `kustomize.toolkit.fluxcd.io/prune: disabled` (the annotation exempts object-level GC only, not a namespace cascade). Hit for real on the 2026-11-07 hermes gateway revert (PR #778): the empty 30Gi PVC had to be recreated by the re-land.

### Fresh-cluster CRD ordering

Things that worked on the old cluster only because objects already existed, fixed in git during the 2026-09-07 rebuild:

- A `kubernetes/apps/<ns>/<app>/` directory without `kustomization.yaml` makes Flux's auto-generated root recurse into `app/`; a single unknown kind (HTTPRoute before Gateway API CRDs) then fails the whole `flux-system` Kustomization dry-run (`livekit`).
- A CRD instance next to the HelmRelease that installs its CRD (`ClusterImageCatalog` beside the CNPG operator) fails dry-run until the operator exists; keep it in a Kustomization that `dependsOn` the operator.
- Chart values that only worked because the release already existed: `zfs-localpv` `zfsNode.securityContext` is the pod-level context, `privileged` there is rejected by server-side apply on a first install.
- Talos `inlineManifests` (the `coredns-custom` patch's `coredns` ConfigMap) apply at bootstrap only. Changing the patch later updates Omni's desired state but not the live ConfigMap. As of 2026-12-09 the ConfigMap is also Flux-managed (`coredns-patch` Kustomization: `apps/kube-system/coredns/coredns-configmap.yaml`, the `biggs.dog:53` -> `10.101.183.97` forward included), so live drift self-heals within a sync instead of needing a manual converge. Keep the Omni patch content identical to the git manifest so a rebuild's bootstrap apply and Flux's reconcile agree.
- Talos `install.diskSelector` in a template patch, `hosts` blocks for cross-cluster names, and the Rook CSI `Driver` CR are the other three that had lived out of band.

### Secrets

- **Do not hardcode secrets** - use SOPS + age for Git-stored secrets, and External Secrets + 1Password for runtime-only secrets.
- **Session storage** - OAuth2 Proxy's session cookie can exceed 4 KB and get chunked, breaking ext-authz subrequests. Use Dragonfly (Redis) to store the session server-side and reduce the cookie to a small ticket.
- **Keep operator public (WAN) IPs out of the repo** - as of the 2026-11-17 scrub the operator's own public addresses read `IP-REDACTED` (the livekit WAN endpoint, the Omni Siderolink externalIP, and the 1Password connect source IP in comments); the real values live in the UDM/ISP configuration, not in the repo. Functional third-party endpoints stay as-is: NextDNS/Cloudflare resolver endpoints (45.90.28.x, 45.90.30.x, 1.1.1.1), the Valve Steam CM server IPs in the games policy comment, and the Z.ai (GLM) A records in the agentgateway-ai comment. If a scan turns up a new operator public IP, redact it in place.

### Agents and MCP

- **The `SandboxAgent` MCP-listing gap is upstream, not config** - when substrate `kind: SandboxAgent` agents run (currently blocked, see Substrate Runtime), they build golden actors and are listed by the kagent REST API (`/agents`), but `MCPHandler.listReadyAgents` lists only `v1alpha2.Agent` and hard-codes `condition.Reason == "DeploymentReady"`; substrate agents report `WorkloadReady`, so they are excluded from `list_agents` and `invoke_agent` returns "not found". This requires an upstream kagent change.
- **substrate >= 0.0.15 dropped ActorTemplate `valueFrom`; kagent 0.10.x requires it** - declarative SandboxAgents can never reconcile on that pairing, so the pin window has no mutually compatible kagent 0.10.x + substrate >= 0.0.15. When judging version compatibility, check the controller-rendered fields against the CRD schema of the pinned control plane, not the vendored Go types.
- **The apiserver->webhook netpol is critical** - Cilium's implicit default-deny dropped all apiserver traffic to the conversion webhook because the apiserver runs on a remote control-plane node. Fixed by explicit ingress rule (`allow-ingress-apiserver-to-sandbox-webhook`) in `clusters/cluster1/kubernetes/apps/network-policies/policies/infra/ai-system.yaml`.
- **Git history is the source of truth for restoration** - when rolling back from partial deployment state, the backup YAML contains generated objects. Restoring from git history (`git checkout <commit> -- <file>`) recovers canonical source manifests.
- **A stdio-only MCP image needs a spec-strict bridge** - codebase-memory-mcp is stdio-only; `supergateway` failed on `notifications/initialized`, while `mcp-proxy` answered 202 and registered cleanly with kagent.
- **A glibc binary can run in a musl bridge image** - codebase-memory-mcp is glibc-linked; stage the binary and glibc runtime via an initContainer into shared emptyDir, then spawn through explicit loader (`ld-linux`).
- **git-sync must be a native sidecar** - run git-sync as an initContainer with `restartPolicy: Always` (native sidecar, k8s >=1.29) ordered before the wait initContainer.

## Future Improvements

- **Cilium Egress Gateway** - route outbound traffic through a dedicated node to stabilize external IPs.
- **Distributed Tracing** - add Jaeger or Tempo for end-to-end tracing across game streaming and agent operations.
- **GPU Metrics Dashboard** - Grafana dashboard for DCGM metrics, game session lifecycle, vLLM scaling events.
- **Substrate agents via MCP (#553)** - DONE: the 2026-10-10 1.0-line pairing (issue #594) ported the 5 cluster-ops agents to plain `Agent` CRs, and the 1.0-line kagent exposes them on its MCP/A2A session surface.
- **Agent hardening** - de-privilege and add `securityContext` to remaining classic agents.
