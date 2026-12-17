# MatrixRTC Path 2 cutover plan: retire lk-jwt-service for Continuwuity's built-in LiveKit token service

Status: plan, not yet executable. Written alongside the lk-jwt-service 0.10.1
pin (branch `livekit/pin-lk-jwt-0.10.1`). Facts verified 2026-12-16.

## 1. Why this plan exists

On 2026-12-09 Flux image automation bumped `lk-jwt-service` 0.10.0 -> 0.11.0
inside the ImagePolicy's then-range (`>=0.9.0 <1.0.0`, commit 69c6c57).
v0.11.0 is a breaking release (element-hq/lk-jwt-service, published
2026-12-09):

- the service can no longer run standalone; it requires application-service
  wiring (`LIVEKIT_AS_TOKEN`/`LIVEKIT_HS_TOKEN` or
  `LIVEKIT_AS_REGISTRATION_FILE`, plus `LIVEKIT_HS_SERVER_NAME`);
- `LIVEKIT_FULL_ACCESS_HOMESERVERS` is removed and ignored if set;
- the application-service model relies on MSC4502 (room-membership checks)
  and MSC4512 (client/server and server/server API proxying), which
  Continuwuity does not implement.

The pod crash-looped on 2026-12-15 with `The app service token(s)
(LIVEKIT_AS_TOKEN/LIVEKIT_HS_TOKEN or LIVEKIT_AS_REGISTRATION_FILE) and
LIVEKIT_HS_SERVER_NAME must be set.` and calls from Sable clients against
the Continuwuity homeserver failed.

Immediate mitigation (same branch as this doc): pin the image to `0.10.1`
and cap the ImagePolicy range at `>=0.9.0 <0.11.0`. v0.10.1 is the security
point release on top of 0.10.0 (RUSTSEC-2026-0650, serde_json bump) published
the same day as 0.11.0; it keeps the standalone behaviour this deployment
uses and is the newest tag below 0.11.0. Flux image automation stays there,
but Renovate's kubernetes manager tracks this image line too and still
proposes >=0.11.0 unless capped in renovate.json (see the tracking section).

There is no path forward to 0.11.0 for this deployment: it needs
MSC4502/MSC4512 homeserver support Continuwuity lacks, and the built-in
service below removes the need for lk-jwt-service altogether.

## 2. Current state (after the pin)

- SFU: `livekit-service` (livekit/livekit-server), hostNetwork; API key and
  secret in the `livekit-config` ConfigMap
  (`clusters/cluster1/kubernetes/apps/livekit/app/livekit-configmap.yaml`).
- Token service: `lk-jwt-service` 0.10.1 in standalone mode
  (`LIVEKIT_FULL_ACCESS_HOMESERVERS=biggs.dog`),
  `clusters/cluster1/kubernetes/apps/livekit/app/lk-jwt-deployment.yaml`;
  its legacy endpoints `/sfu/get`, `/get_token`, `/healthz` are exposed on
  `livekit.biggs.dog` by `livekit-route.yaml`.
- Homeserver: Continuwuity
  (`clusters/cluster1/kubernetes/apps/matrix/continuwuity/`; image
  `ghcr.io/continuwuity/continuwuity:main`, digest-pinned, Renovate-tracked)
  advertises the legacy transport via
  `CONTINUWUITY_MATRIX_RTC__FOCI='[{ type = "livekit", livekit_service_url =
  "https://livekit.biggs.dog" }]'`.
- Clients: Sable (SableClient/Sable) uses the legacy `livekit_service_url`
  flow: OpenID token -> `POST https://livekit.biggs.dog/get_token` ->
  LiveKit JWT.
- This is exactly the setup Continuwuity documents today
  (continuwuity.org/calls/livekit), which lk-jwt-service <= 0.10.x supports.

## 3. Path 2: target state

Continuwuity's built-in LiveKit token service — upstream PR
continuwuation/continuwuity#2671
(https://forgejo.ellis.link/continuwuation/continuwuity/pulls/2671, "feat:
Builtin livekit token service", opened 2026-12-09 by @Henry-Hiles, closes
#1432 and #2091; still open and unmerged as of 2026-12-16, last updated
2026-12-15):

- new `[global.matrix_rtc.livekit]` config section: `url`, `api_url`,
  `api_key`, `api_secret` / `api_secret_file`, `allow_remote_publishing`
  (env `CONTINUWUITY_MATRIX_RTC__LIVEKIT__*`);
- with the section set, Continuwuity advertises the SFU as an `m.livekit`
  transport on `/_matrix/client/v1/rtc/transports` and implements MSC4195
  itself: `POST /_matrix/client/v1/rtc/livekit/get_token`,
  `POST /_matrix/client/v1/rtc/livekit/delegate_delayed_leave`,
  `POST /_matrix/federation/v1/rtc/livekit/get_token`, plus
  `POST /_continuwuity/livekit/webhook`;
- upstream explicitly does not support running `lk-jwt-service` alongside
  (appservice or standalone); the PR changelog states `lk-jwt-service` is
  no longer needed.

Client half: Sable must ship MSC4195 support (`m.livekit` transport
selection plus the stable `get_token` endpoints; matrix-js-sdk already
exposes `getLivekitToken`). Sable's call code today follows the legacy
`livekit_service_url` variant.

## 4. Preconditions

1. #2671 merged into Continuwuity `main` and present in the image this repo
   runs (`ghcr.io/continuwuity/continuwuity:main`, digest-pinned; Renovate
   opens the digest update PR).
2. A Sable release with MSC4195 support exists and is verified against a
   test Continuwuity running the merged build.
3. `allow_remote_publishing` decision made (default `false`: remote users
   may watch and listen on our SFU but not publish through it).
4. 1Password item `livekit-credentials` (properties `key`, `secret`) stays
   the source of the SFU key pair, but it is not the only copy today: the
   same pair sits in plain text in `livekit-configmap.yaml` (`keys:` map),
   which a 1Password rotation alone will not update. Fold that copy into
   the cutover and hand the pair to Continuwuity.
   the single source of the SFU key pair; the same pair must appear in the
   LiveKit config and be handed to Continuwuity.

## 5. Cutover sequence

Ordering matters: clients upgrade first, then the homeserver flips, then
lk-jwt-service is removed. Do not run both token issuers against the same
SFU for long (see risks).

### Step 1 — clients (in-repo web client: repo change)

Deploy MSC4195-capable Sable to every user. While Continuwuity still
advertises only the legacy transport, upgraded clients keep working exactly
as before (legacy fallback).

Two delivery paths:

- In-cluster web client (repo change): this repo self-hosts Sable at
  `sable.biggs.dog` (`clusters/cluster1/kubernetes/apps/matrix/sable/app/deployment.yaml`,
  image `ghcr.io/sableclient/sable`, digest-pinned by hand — no Flux
  ImagePolicy, no Renovate rule). Bumping that digest to an MSC4195-capable
  build is a repo change.
- External builds (no repo change): Sable desktop/mobile clients users run
  outside the cluster; each user updates independently.

### Step 2 — homeserver config (one PR)

a. `livekit-configmap.yaml`: add the webhook — required by the upstream
   guide; without it, kicked or banned users can rejoin calls because their
   tokens cannot be revoked:

       webhook:
         api_key: <livekit key>
         urls:
           - https://matrix.biggs.dog/_continuwuity/livekit/webhook

   `matrix.biggs.dog` already routes `/_continuwuity/` to
   `continuwuity-service:8080`. Also set `room: auto_create: false` —
   Continuwuity creates LiveKit rooms via the API on users' behalf. Verify
   the SFU pod can reach the gateway on 443 for webhook delivery. The SFU
   pod is `hostNetwork`: namespace-scoped CiliumNetworkPolicies do not
   apply to it (only a CiliumClusterwideNetworkPolicy with a nodeSelector
   does), so do not add a livekit-namespace egress rule for it. The livekit
   namespace carries no default-deny egress, so this egress should already
   be unfiltered — if a test call shows otherwise, address it with a
   clusterwide policy, not a namespace CNP. Ingress is already fine: the
   webhook hits `matrix.biggs.dog`, the public gateway hairpin, which the
   matrix namespace's `allow-ingress-from-gateway` permits; only a
   cluster-internal `*.svc.cluster.local` webhook URL would need an
   explicit matrix ingress rule.

b. New ExternalSecret under
   `clusters/cluster1/kubernetes/apps/matrix/continuwuity/app/` for the
   matrix namespace (secrets are namespace-scoped; the existing
   `livekit-credentials` ExternalSecret lives in `livekit`), same
   `remoteRef` (1Password item `livekit-credentials`, properties `key` and
   `secret`).

c. `continuwuity-statefulset.yaml`: add the built-in service config, keeping
   the legacy `CONTINUWUITY_MATRIX_RTC__FOCI` entry during the transition so
   un-upgraded clients keep working (dual advertisement; removed in step 4):

       CONTINUWUITY_MATRIX_RTC__LIVEKIT__URL=wss://livekit.biggs.dog
       CONTINUWUITY_MATRIX_RTC__LIVEKIT__API_KEY     (secretKeyRef)
       CONTINUWUITY_MATRIX_RTC__LIVEKIT__API_SECRET  (secretKeyRef, or
                                                      API_SECRET_FILE from a
                                                      mounted secret file)

   Leave `api_url` unset at first: Continuwuity then calls
   `https://livekit.biggs.dog`, the same gateway-hairpin path
   lk-jwt-service used, and the matrix namespace already allows egress to
   the gateway on 443 (`allow-egress-to-gateway` in the matrix CNPs).
   Alternative: `CONTINUWUITY_MATRIX_RTC__LIVEKIT__API_URL=http://livekit-
   service.livekit.svc.cluster.local:7880` plus a new matrix -> livekit
   egress rule.

### Step 3 — verify the built-in path

- `/_matrix/client/v1/rtc/transports` (stable and `org.matrix.msc4143`
  unstable) shows `m.livekit` with `url: wss://livekit.biggs.dog`.
- `POST /_matrix/client/v1/rtc/livekit/get_token` returns a JWT for a room
  the caller has joined.
- The LiveKit webhook reaches Continuwuity (join/leave visible in HS logs).
- A Sable (MSC4195 build) <-> Sable call works: media flows and leave
  events fire.

### Step 4 — retire lk-jwt-service (one PR, after every client is upgraded)

- Delete `lk-jwt-deployment.yaml`, `lk-jwt-service.yaml` and
  `livekit-credentials.yaml` from
  `clusters/cluster1/kubernetes/apps/livekit/app/`.
- `livekit-route.yaml`: drop the `/sfu/get`, `/get_token` and `/healthz`
  rules; keep the default rule to `livekit-service:7880`.
- Remove `allow-egress-lk-jwt-to-matrix` and `allow-egress-lk-jwt-to-livekit`
  from `network-policies/policies/apps/livekit.yaml`.
- Remove `imagerepository-lk-jwt-service.yaml` and
  `imagepolicy-lk-jwt-service.yaml` plus their entries in
  `flux-system/image-automation/kustomization.yaml`.
- Remove the legacy `CONTINUWUITY_MATRIX_RTC__FOCI` entry (if still present
  from step 2).
- Remove the `ghcr.io/element-hq/lk-jwt-service` Renovate packageRule from
  `renovate.json` (added by the pin) so it does not outlive the service.
- Refresh the cross-reference comment in
  `network-policies/policies/infra/observability.yaml` (it cites
  `allow-egress-lk-jwt-to-matrix` as a pattern example) so it does not point
  at a removed policy.
- The livekit Flux Kustomization has `prune: true`; deletions apply on
  merge.

## 6. Risks and rollback

- Mixed-client calls during the dual-advertisement window: legacy and
  MSC4195 clients may derive different LiveKit room names for the same slot
  (room naming is a per-implementation detail), splitting media. Keep the
  step 2 -> step 4 window short and schedule it when few calls are expected.
- Rollback before step 4: `git revert` the config commit; the legacy `foci`
  entry plus lk-jwt-service (pinned 0.10.1, still reconciled) restore the
  old flow. The pin's manifests stay in history and are compatible with
  either state.
- Rollback after step 4: revert the retirement commit (every deleted file
  returns at 0.10.1) and re-add the legacy FOCI entry.

## 7. Tracking

- Upstream PR:
  https://forgejo.ellis.link/continuwuation/continuwuity/pulls/2671 (open;
  re-check review state before scheduling the cutover)
- lk-jwt-service releases: v0.11.0 (breaking, 2026-12-09) and v0.10.1
  (security backport, 2026-12-09) —
  https://github.com/element-hq/lk-jwt-service/releases
- Sable MSC4195 support: SableClient/Sable (call code currently on the
  legacy `livekit_service_url` flow)
- Revisit triggers: #2671 merge; or Continuwuity adding MSC4502/MSC4512
  support (not expected to change this plan — upstream rejects
  lk-jwt-service outright).
