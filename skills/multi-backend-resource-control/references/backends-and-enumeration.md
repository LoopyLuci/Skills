# Backends, enumeration, stable identity, capability matrix

Reusable depth for building a unified inventory across heterogeneous backends. The
fleet implementation lives in the app; this is the domain table to check enumeration
and id choices against.

## Per-backend matrix

| Backend | kind | Availability probe | Enumerate | Stable id | Capabilities |
|---|---|---|---|---|---|
| qemu / kvm (libvirt) | vm | `qemu-system`/`qemu-img` present; libvirt connect OK | list domains/VMs by name | name | start/stop/reboot, snapshots, console/display |
| vmware | vm | `vmrun`/vmx present | list VMs by name | name | lifecycle, snapshots, networks |
| virtualbox | vm | `VBoxManage` present | list VMs by name | name | lifecycle, snapshots, USB/network/folders |
| hyperv | vm | `Get-VM`/`vmwp` present | list VMs by name | name | lifecycle, checkpoints, virtual switches |
| wsl | vm (distro) | `wsl -l -q` | distro names | distro name | lifecycle, import/export, default distro |
| docker | container | `docker version`/ping OK | list containers (all=True) | container id | start/stop/restart/remove/exec; images/networks/volumes |
| podman | container | `podman ps`/socket OK (rootless) | list containers | container id | same as docker (rootless) |
| kubernetes | pod/cluster | kubeconfig + reachable API | contexts + all pods (all namespaces) | `ns/name` | exec, deployments/services/ingresses, context switch |

Availability is probed from the engine's own registry (what is installed/running), not
assumed. A backend that is installed but offline (refused socket, unreachable API) is
`available:false` with the underlying reason — not silently dropped.

## Unified schema

Every workload: `{kind, backend, id, name, state, namespace?, ...}`. `kind` is one of
`vm | container | pod | cluster`. Keep extra per-backend detail in a nested field or a
side map so the normalized row stays stable across backends.

Stable-id rules (what resolve/operate/diff key on):
- VM → the VM/distro name (stable across restarts).
- Container → the container id (not the name; names can change/collide).
- Pod → `namespace/name` (a bare pod name is ambiguous across namespaces).
- Cluster → the context/cluster name.
Never key on list indexes or volatile runtime ids.

## Capability matrix (tool × transport)

One row per tool, one column per backend; entries `supported` or `unsupported: <reason>`.
A backend that cannot do something must fail with a named unsupported/unreachable error
carrying the underlying reason — never an empty success or a synthesized result.

- Distinguish **genuinely empty** (queried successfully, zero rows) from **probe
  failed** (unreachable/error). An empty array from a failed probe is indistinguishable
  from a real empty and hides the outage — return `unavailable`/error instead.
- Test the negative per backend: every supported pair gets a real call; every unsupported
  pair asserts the specific unsupported error. A happy path on one backend tests the
  abstraction, not the backends.

## Isolation rule

Enumerate per backend in its own try/except. One backend's failure becomes that
backend's `enumeration_error`/`reason`; it never raises and never hides the others.
The snapshot always returns and stays consistent (Σ per_backend == total ==
len(workloads)). If a snapshot can raise, it is wrong.

## Intelligence hooks

- auto-select: priority order (most direct/common first) + explicit preferred override;
  return null when nothing is available for that kind.
- duplicates: group by `name` across backends; report same-name workloads in different
  backends (naming/dedup, not a error by default).
- diff: key by (backend, kind, id); classify added/removed/changed (state differs).
- health: map state → healthy/stopped/unknown; unknown when the backend cannot report.
- stream/inspect: VMs → the existing streaming sidecar (e.g. QMP screendump); containers/
  pods → logs/exec.
