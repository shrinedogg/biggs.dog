# Omni ConfigPatches — cluster1 (`biggs-dog`)

Version-controlled copies of the Talos machine-config patches that Sidero Omni
applies to **cluster1** (the `biggs-dog` cluster), managed by the Omni instance
running on cluster0 (`omni.biggs.dog`).

These are Omni `ConfigPatches.omni.sidero.dev` resources, captured from live
Omni on 2026-12-31. Each file is one ConfigPatch. Omni merges them, in scope
order, into each node's rendered Talos machine config.

## Why this is not in the Flux tree

These are Omni resources applied through the Omni API (`omnictl`), not the
Kubernetes API. This directory lives at the repo top level, outside every Flux
sync path (`clusters/cluster0`, `clusters/cluster1`), on purpose: Flux never
reconciles them. See `docs/NOTES.md`, "Per-machine Omni `ConfigPatch`es".

They previously existed only inside Omni plus a git-ignored local copy under
`.omni/cluster1/self-hosted/`. This directory makes them tracked.

## Scope, decided by `metadata.labels`

| label | applies to |
| --- | --- |
| `omni.sidero.dev/cluster-machine: <uuid>` | one node in the cluster |
| `omni.sidero.dev/machine-set: <set>` | a machine set (`biggs-dog-control-planes`, `biggs-dog-workers`) |
| `omni.sidero.dev/cluster` only | every machine in the cluster |

Precedence, lowest to highest: Cluster -> MachineSet -> ClusterMachine -> Machine.

## Inventory

Per-node base patches (`10-*`, hostname + install disk + kernel args + NIC):
`control-01-base`, `worker-01-base`, `worker-02-base`, `worker-03-base`,
`worker-04-base`, `nv-01-base`.

Cluster / machine-set (`500-*`): `control-planes-etcd-apiserver`,
Cluster / machine-set (`500-*`): `control-planes-etcd-apiserver`,
`workers-nodeip`, `cluster-coredns-kubelet`.

Per-node extras: `control-01-nodeip` (500), `nv-01-gpu-taint` (400),
`control-01-nfsd` (501), `*-user-namespaces` (520, one per node),
`nv-01-steam-volume` (530).

Not captured here (Omni system-owned, controller-managed): the `900-*`
kubernetes-upgrade patches and `950-discovery-service`. The `000-initial-machine-config`
first-connect snapshot is also omitted.

## Change vs. live Omni (2026-12-31)

The five per-node base patches (control-01, worker-01..04) each carried:

```yaml
machine:
  install:
    grubUseUKICmdline:
      $patch: delete
```

That `$patch: delete` targets a field that is **not present** in the rendered
machine config, so Omni failed config generation for those five nodes with:

```
patch delete: path 'machine.install.grubUseUKICmdline' in document '/v1alpha1':
failed to delete path 'machine.install.grubUseUKICmdline': lookup failed
```

recorded as `lastconfigerror` on each of the five `ClusterMachineConfigStatus`
resources. nv-01 never carried the stanza and stayed clean — the differential
control that pins the cause.

The field is already absent from the rendered config, so the stanza was removed
here. The rendered machine config is unchanged; this only clears the generation
error. **Live Omni still reports the error** until these corrected patches are
applied back through Omni. The cluster is currently locked, so changes are gated.

## Applying

Read-only inspection uses the Sidero MCP server or `omnictl get configpatch`.
To push a corrected patch back to Omni, apply it through Omni (the user owns
live Omni changes):

```sh
omnictl apply -f omni/cluster1/configpatches/<file>.yaml
```

Caveat: cluster1 is `managed-by-cluster-templates`. Config patches carrying the
`omni.sidero.dev/cluster` + `omni.sidero.dev/cluster-machine` labels are deleted
by `omnictl cluster template sync` (siderolabs/omni#2593). Automating a safe
Git -> Omni path for these is tracked separately; until then, treat this
directory as the version-controlled record, not a live sync source.
