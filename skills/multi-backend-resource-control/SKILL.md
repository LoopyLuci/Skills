---
name: multi-backend-resource-control
description: "Use when adding inventory/operate control across backends."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [windows, linux, macos]
metadata:
  hermes:
    tags: [inventory, multi-backend, lifecycle, orchestration, cli, api, mcp, gui, verification]
    related_skills: [cross-project-integration-analysis, service-console-desktop-app, test-driven-development]
---

# Multi-backend resource control

Give one application a single, intelligent view and control plane over resources it
does not own directly — VMs, containers, pods/clusters — spread across heterogeneous
backends (QEMU/KVM/libvirt, VMware, VirtualBox, Hyper-V, WSL, Docker, Podman,
Kubernetes). The distinguishing property: one normalized inventory, one operate
dispatch, one surface (ops/MCP-API + CLI + GUI) an agent can drive without a human,
verified against the real engines, not mocks.

## When to use
- "automatically detect and control all my VMs/containers/clusters" across backends.
- A start/stop/restart/exec that behaves the same regardless of which backend hosts it.
- Exposing that control through ops (MCP/API) + a CLI + a GUI panel, with deep
  per-backend views that degrade gracefully.
- The app is the single automatic owner: reinstallable from scratch, credentials and
  config in its encrypted store, agents drive every step without the user.

## Order of work

1. **Enumerate each backend in isolation; never let one failure hide the rest or raise.**
   Probe availability from the engine's own registry. Enumerate per backend inside
   try/except. A missing/offline backend becomes `{available:false, reason:...}` in
   the result — never an exception, never a dropped workload. The snapshot must always
   return and stay consistent: Σ per_backend == total == len(workloads).

2. **Normalise to one schema with stable ids.** Every workload becomes
   `{kind, backend, id, name, state, ...}`, `kind` ∈ vm/container/pod/cluster, id
   stable per kind (VM→name, container→id, pod→`ns/name`, cluster→name). Stable ids
   are what resolve/operate/diff key on — never volatile indexes.

3. **Add a unified `Resource` + operate dispatch.** `resolve(filters)` searches the
   inventory for one handle; `operate(resource, action, **kwargs)` dispatches to that
   backend's own method (VM start/stop/restart/reboot; container
   start/stop/restart/remove/exec; pod exec). Validate the action is allowed for the
   kind BEFORE dispatching; unsupported action → named `not_supported`, missing
   resource → `not_found`. Never fabricate a success. Mock backends to test the
   dispatch mapping deterministically; verify resolve/operate for real on disposable
   resources.

4. **Add the intelligence layer.** auto-select backend for create/attach (priority +
   preferred override); cross-backend duplicate-name report; snapshot diff
   (added/removed/changed keyed by stable id); per-workload health from state; a
   stream/inspect hint (VMs via the existing streaming sidecar, containers/pods via
   logs/exec).

5. **Expose one control surface, three ways.** Register the ops in the app's MCP/API
   catalog (agents/tools speak only the normalized surface); add CLI subcommands
   (ls/resolve/operate/diff/auto-select/duplicates/health/stream/<deep>); add a GUI
   panel that renders the inventory (worker-thread refresh, pure render function
   testable headless). Deep per-backend ops report gracefully when a backend is
   unreachable.

6. **Verify with real engines, not just mocks.** Mocks prove the dispatch mapping;
   the real proof is: resolve real known workloads (correct backend/kind), operate a
   disposable resource for real (start/stop → ok; stop/reboot on a stopped VM → the
   correct "not running" error), and run the full suite green with no stubs. Report
   measured values, not "seems solid."

7. **Add depth, reinstall, and guest operations — only what the backends implement.**
   Grep each backend for the method before wiring an op; an op for a method the
   backend does not implement is fabrication. Depth ops (snapshots/export/import/
   shutdown) dispatch to the backend and raise a named `not_supported` when it lacks
   the method; guest depth (exec/info/file-read/file-write via QMP) is qemu-specific.
   A reinstall chains: build the cloud-init seed from the encrypted store (no
   password argument) → attach it as a CD-ROM → boot the VM → verify via a polling
   `guest_exec` (until exit 0). It needs `insert_cdrom`/`start_vm`/`guest_exec` and
   is destructive — say so in the op and the docs.

## Always-on rules (this user)
- Working, verified artifacts — never stubs, never analysis in place of evidence.
  Run the full suite green and live-verify the real path before claiming done.
- Exhaustive scope: implement every requested phase, not the top-ranked one. An
  explicit "proceed with all" means every unbuilt phase, each live-verified.
- English only. "Proceed" = act immediately; do not ask confirmation for reversible
  steps.
- The app is the single automatic owner: reinstallable from scratch with credentials
  and configuration in its encrypted store, and an agent must drive every step with
  no human intervention.
- Report the failure; never fabricate a plausible-looking result. A named
  "unsupported/unreachable" is a valid answer; a fake success is not.

## Pitfalls
- **Run a project's tests/CLI with its own `.venv` python via the `terminal` tool —
  not `sys.executable` or an `execute_code` subprocess.** The agent's own interpreter
  can be a different (and here blocked/broken) Python, so importing the project fails
  with unrelated `ImportError`s (e.g. pydantic) that look like your bug. Use the
  project's declared venv/test command.
- **When a test fails, decide whether the implementation or the expectation is wrong
  before editing code.** A correct diff reporting `removed:1` failing a test that
  asserted `removed:0` is a bad test, not a bug — fix the expectation, verify against
  the spec/real behavior first.
- **An unreachable backend must report unavailable with a reason — never return empty
  arrays that look like "nothing there."** Distinguish "queried successfully, zero
  rows" from "probe failed"; an empty result from a failed probe is indistinguishable
  from a genuine empty and hides the outage.
- **Isolated enumeration must never raise and never hide.** Per-backend try/except with
  `available:false, reason` is what keeps one offline backend (a refused socket, an
  unreachable cluster) from blanketing the fleet. If the snapshot can raise, it is wrong.
- **Never fabricate an unsupported capability.** A transport/engine that cannot do
  something fails with a named unsupported/unreachable error carrying the underlying
  reason — not an empty success or a synthesized result. Grep the backend for the
  method BEFORE wiring an op: expose only methods the backend actually implements,
  or the op itself is a lie.
- **An op and a helper can share a name, and the op shadows the helper.** If an op
  is named `guest_exec` and the depth helper is also `guest_exec`, calling
  `guest_exec(...)` inside the op recurses into itself. Qualify helper calls via the
  module (`depth.guest_exec(...)`) or rename one — never rely on the bare name.
- **Bulk/regex edits can swallow a decorator or a `def`.** A regex that replaces up
  to a lookahead boundary can delete a `@cat.op(...)` line or mis-indent a `def`,
  leaving an `IndentationError` that looks like a logic bug. After any bulk/regex
  edit, import/compile the file (`python -c "import mod"`); prefer precise string
  anchors over a greedy boundary, and re-read the region before re-patching.

## References

- [references/backends-and-enumeration.md](references/backends-and-enumeration.md) — per-backend enumeration and stable-id scheme, the unified schema, the tool×backend capability matrix, and the unreachable-vs-empty / isolation rules.
- [references/provisioning-from-encrypted-store.md](references/provisioning-from-encrypted-store.md) — provisioning/reinstall from an encrypted credential store: source creds from the store (no password argument), hash with the target scheme, JSON-shaped creds, raise-not-fabricate, delegate to a proven builder.
