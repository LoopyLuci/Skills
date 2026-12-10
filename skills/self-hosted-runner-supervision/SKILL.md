---
name: self-hosted-runner-supervision
description: Use when supervising self-hosted runner fleets.
version: 0.1.0
author: Hermes Agent
license: MIT
tags: [github-actions, self-hosted-runners, windows, wsl2, supervision]
related_skills: [verified-release-artifacts, github-repo-bootstrap]
metadata:
  hermes:
    tags: [github-actions, self-hosted-runners, windows, wsl2, supervision]
    related_skills: [verified-release-artifacts, github-repo-bootstrap]
---

# Self-hosted runner supervision

Operating a local supervisor that owns a fleet of ephemeral GitHub Actions runners (native Windows slots and/or slots inside a WSL2 distro) on one host, for repositories the user owns.

## When to Use

- Setting up or operating a local supervisor for ephemeral GitHub Actions runners (Windows native slots, WSL2-distro slots, or both)
- Taking a runner pool from first registration to production traffic (probe → smoke → recovery tests → live)
- Debugging fleet state: slots offline/conflicting, sleep/wake survival, quarantine loops, infra failures misclassified as real failures
- Changing fleet shape: slot counts, thread/memory budgets, CPU pinning, per-slot compiler caches

## Probe before live — mandatory, in this order

1. **Deploy in probe mode first.** Probe runners register with ONLY the probe label (e.g. `autorunners-probe`) plus their own runner name — no default labels — so smoke jobs can target them by name (`runs-on: [autorunners-probe, <runner-name>]`) while no real workflow job can match. Flipping live before probe smoke passes puts unverified runners in the path of real work.
2. **Smoke every slot with the real workflow commands** (same build commands production uses), asserting from inside the job: thread env vars, CPU affinity actually seen, bash identity, per-slot compiler-cache wrapper. A slot that cannot run the real build is not "probably fine".
3. **Recovery tests before live:** simulated AND real sleep/wake, kill a listener, kill the supervisor service (scheduler must restart it), health-gate quarantine, and infra-failure re-run classification (below).
4. **Flip per pool, verify both sides** (see Verification). Live registration adds the supervisor label, host name, runner name and pool labels; GitHub adds `self-hosted`/OS/arch defaults.

## Budgets and enforcement — read back, never assume

- Treat thread and memory budgets as hard caps validated on load and on every change: sums over enabled pools in enabled repos (threads, memory) must never exceed the cap, and per-platform CPU plans must be disjoint. Pin the shipped config with unit tests so a config edit that breaks the budget fails CI, not production.
- Size slots from measurements, not guesses: benchmark cold builds at N concurrent slots, watch per-build latency flatten, and set the per-slot memory cap above the observed anonymous-memory peak with headroom. Record the table in a THREADS-style doc next to the config.
- Enforcement must be read back from the OS (Windows job-object affinity/limits; cgroup `memory.max` + `taskset` affinity in WSL) and surfaced per slot — config claiming a limit the OS did not apply is a silent lie.
- Never edit shared VM sizing (`~/.wslconfig`) from the supervisor: it restarts every distro on the VM, including ones it does not own.

## Health gates, stale sessions, sleep/wake

- Health-check a slot before (re)registration; a failing slot quarantines (takes no jobs) instead of flap-registering — registration is the reward for passing, not the test.
- Expect GitHub to hold the previous session after a crash, kill, or sleep: re-registration then conflicts for minutes. Self-heal by unregistering stale offline registrations on startup and retrying on conflict within the health gate — do not declare failure (or success) during the conflict window.
- Slots must stop on suspend and re-check + re-register on resume; install both a logon task and a wake task (wake task tells a running supervisor, or becomes it if none runs — single-instance guard decides).
- `health_check` on an Idle/Busy slot does NOT run now — it only schedules a re-check before the next job. To force a synchronous full check, pause the slot/pool first (any non-Idle/Busy state runs it immediately), then resume. And a full check's probe compile stops its own short-lived cache server afterward (slot.sh design: the slot's in-scope server takes over at run time), so health checks never accumulate compiler-cache counters — do not use them to verify cache telemetry.
- Job post-run cleanup can delete shared tooling outside the slot (e.g. the rustup primer in the shared rustup home): the signature is a job succeeding, then the immediate post-job health check failing on every slot that ran ("rustup not runnable", "cannot start rustc (os error 2)") while the toolchains themselves are intact. Check the primer/binary file itself first — absence there, not slot corruption, is the usual cause.
- Self-heal shared primers in `prepare()`: probe the primer by ABSOLUTE PATH, never by name on PATH — a stray same-name binary elsewhere on PATH passes a name probe (exit 0) while the cargo-bin shims, which are symlinks to the primer, dangle and every spawn fails. Restore by downloading to a per-process temp file and atomically renaming (concurrent slot prepares race on a shared temp path: "Text file busy" / partial downloads). On Windows the primer and shims live in the shared cargo bin beside the pool root, not per-slot.
- An Idle slot's last health pass can predate shared-tooling breakage (health defers on Idle): after a shared-tooling incident, force-check an Idle slot before declaring the fleet healthy, or the next job prep fails it mid-flight.

## Recovery classification

- Re-run only infrastructure failures (network, setup, runner-connectivity), capped by max attempts; never re-run real test failures — re-running those burns the fleet and hides signal.
- Prove it with two dedicated jobs: one that fails like infra on first attempt only (must be re-run and pass) and one that fails like a real test every time (must be left alone).
- Classify `Lost` jobs by the listener's exit signal before tuning anything: repeated SIGTERM (exit 15) mid-job plus clean exits (exit 0) while idle, with quick health passes in between, means something external is terminating the listener (a co-tenant fleet sharing the distro/VM is the usual suspect) — not OOM (SIGKILL) and not slot code. Listener restart + infra re-run is the mitigation; structural isolation (dedicated distro/user per fleet) is worth the churn only if terminations recur often.

## Config persistence trap

- A supervisor that saves config via serde TOML rewrites the file: inline comments are dropped and serde defaults become explicit (`enabled = true`, `env = {}`). After a flip made through the API, restore the commented repo version carrying only the intended line change, then prove load-equivalence by parsing both files and diffing — differences must be only those explicit defaults.

## Deploying a new build to a live host

- Quiesce before replacing the supervisor: confirm every slot is Idle, or pause the pool, so no job is running. Killing the daemon with a slot Busy interrupts that job — it is recorded lost/infra and burns one of the auto-rerun attempts on infrastructure that was never real.
- Stop any running GUI/other product binaries from the install dir *before* the deploy copy step: deploy scripts typically stop the daemon, copy new exes, then start it — a running GUI locks its own exe, the copy fails after the daemon is already stopped, and the fleet stays down until someone reruns the deploy. Kill the GUI process first, then copy + start.
- After restarting, poll until the supervisor reports every slot live/idle/health-pass AND the GitHub LIST shows the new runner ids with the expected labels. Local status flips on the new process instantly; registration lags and ids rotate, so a green local status alone is not a finished deploy.

## Auditing an inherited fleet (another agent/project state)

- Reconstruct state from artifacts, not claims: git status/log + the project's progress log, then a three-way runner check — supervisor ping/status (mode/state/health/runner id), OS processes (supervisor + listeners; ignore unrelated legacy Runner.Listener processes by executable path and start time), and the GitHub runners LIST (status/busy/labels). Add scheduled-task state (Ready + last result) for autostart/wake claims.
- Uncommitted working-tree changes may already be built and deployed: compare target/ and install-dir binary timestamps/sizes before assuming source != running system. Re-run the project's own suites (unit + live interface clients) for fresh evidence instead of trusting the log's last entry.
- A progress log that ends mid-step plus modified files and fresh build artifacts is the signature of an interrupted handoff — finish and commit that step before starting the next.

## Verification — both systems of record, every time

- The supervisor's own status flips instantly (new mode, new runner ids); GitHub lags until re-registration completes. Verify in BOTH: supervisor `status` (mode/state/health/runner id) AND the GitHub runners LIST endpoint (status/busy/labels). Poll until they agree; report the lag rather than declaring success from local status alone.
- Distinguish registration lag from GitHub-side event lag: during GitHub partial outages, workflow-run creation (and runner LIST updates) can lag many minutes after a push/registration that succeeded locally. Cross-check `ls-remote`/local HEAD and the runs LIST API before concluding an event was lost, and re-poll — do not re-push or amend solely to force a run.
- Runner ids rotate on re-registration — get-by-id 404s after a restart are churn, not errors. Always use the LIST endpoint.
- Pause/resume, redeploy, and every re-registration rotate runner ids: after any such cycle, re-read ids from the GitHub LIST before reporting them — quoting pre-cycle ids is reporting another fleet's state.
- Before triggering a workflow to exercise the fleet, read the target repo's workflow files: confirm the trigger you plan to use exists (many repos have no `workflow_dispatch`) and that its `runs-on` labels match what `labels_for` returns for the pool's current mode. A trigger that doesn't exist, or labels the pool no longer presents in live mode, wastes a cycle discovering a queue that will never drain.
- A zero-valued counter after a transition is not proof of breakage: check whether what actually ran exercised the instrumented path (a non-compiling job legitimately leaves compiler-cache counters at zero).
- Compiler-cache stats live and die with the per-slot server process (restarted on every (re)registration/job cycle), and the supervisor aggregates them on a slow loop (30 s) — read telemetry at least one loop after a compile, and verify the server directly (`sccache --show-stats` with the slot's full env: wrapper path, SCCACHE_DIR, SCCACHE_SERVER_PORT) before calling the pipeline broken.
- `cache_size` in sccache's stats JSON can read null/0 until the first cache write lands — cache_mb=0 alone is not breakage evidence; after a write it becomes numeric.
- Manual in-slot probe compiles must mirror the slot job env exactly (`ctx.env()` / slot `.env`): a missing `CARGO_INCREMENTAL=0` or wrong wrapper/dir/port silently classifies compilations not-cacheable (`incremental`/`missing input` in not_cached). Use a library crate — bin-crate compilations are not cacheable. On Windows remember base() is the pool root's parent: wrapper and caches live beside the pool root, not inside the slot dir. Never run bare `cargo clean` from a probe dir when CARGO_TARGET_DIR is set in the inherited env — it cleans the entire shared target dir; point CARGO_TARGET_DIR at a probe-local dir first or remove only the probe's own target subdir.
- When driving WSL slot helpers from a distro that does not automount every host drive, pipe the script over stdin (`wsl.exe -d <distro> -u root --exec bash -s < file`) instead of referencing a /mnt/<drive> path that may not exist.
- Seed in-memory counters from the durable ledger at startup instead of zeroing them: count finished jobs per slot from the deduped ledger (dedupe key slot+started) at slot creation, and verify by comparing status counts to ledger counts after a restart. For compiler-cache stats, persisting last-known values only bridges a supervisor restart until the first live probe overwrites them — live counters still reset whenever a per-slot server restarts, so never present seeded cache numbers as cumulative history. Say which source (live vs seeded vs ledger) a number came from.

## Security posture

- Bind supervisor interfaces to loopback only; authenticate with a bearer token stored in the user data dir, re-read by clients per call (survives rotation), never printed or committed.
- Public repo + self-hosted runners: never run untrusted/fork code on your own runners (`pull_request_target` self-hosted jobs are RCE on your host). The supervisor repo's own CI runs on GitHub-hosted runners; self-hosted capacity is for the owner's trusted workflows only.
- `runs-on` labels are a routing policy, not just a selector: generic `[self-hosted, Linux, X64]` lets ANY fleet registered on the repo (including sandbox fleets sharing the distro) take the job — and their provisioning/teardown can interfere with your slots (terminated listeners, deleted shared tooling). Requiring your supervisor's label gives deterministic routing to health-gated slots at the cost of overflow parallelism; choose deliberately and record the choice.
- Destructive supervisor ops (stop, unregister, rotate token) require explicit confirmation enforced server-side on every interface — a UI checkbox is UX, not the security boundary.
