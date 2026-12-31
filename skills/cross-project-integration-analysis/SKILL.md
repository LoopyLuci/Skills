---
name: cross-project-integration-analysis
description: "Use when integrating or consolidating multiple projects."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [integration, architecture, planning, research]
    related_skills: [systematic-debugging, test-driven-development]
---

# Cross-Project Integration Analysis

Produces an exhaustive seam-level analysis and a phased, effort-ranked integration plan document when the user asks how to integrate one of their projects into another, how two of their projects should work together, or how several sources should be consolidated into one product.

## When to use

The deliverable is a markdown doc in the primary repo's `docs/` — exact seams, ranked patterns, phased plan — not a chat summary. For a deep audit/analysis request (what exists/works, gaps/bugs, missing, optimal upgrade), add a current-state/feature inventory, a gap/bug register with severity/evidence/recommendation, and a phased P0/P1/P2 upgrade plan; treat only real integration seams as integrations, and document the rest as gaps. Commit only when the user asks or the project workflow requires it; otherwise report the doc as uncommitted.

## Procedure

1. **Verify both repos at current HEAD.** `git fetch` the other repo before reading it; a same-day merge can add whole subsystems that reshape the recommendation. Record both commit SHAs in the doc header.
2. **Inventory each side's integration surface from source, not docs.** Read the transport/backend modules for exact wire detail: ports, protocol framing, auth handshake, function signatures, config file shapes, tool/command lists. Never infer a wire format from a README claim — verify it in the code. For a config-only pattern, extract the *registration API* itself from the server's route code: the exact request payload schema, what the route does immediately after persisting (a connect call whose success/failure lands in the response tells you a failed handshake surfaces at registration time, not first use), the table it persists to, and the trust defaults applied to the new connection. When prescribing a config file, check the target repo's `.gitignore` and a fresh checkout — a recommended file that is git-ignored or absent from a fresh clone is a real placement note for the doc.
3. **Map the direction of every candidate seam.** For each connection, determine which side is client and which is server *before* recommending it — a provider-shaped suggestion can be impossible in the reverse direction, and the workable pattern may look nothing like the obvious one.
4. **Identify the complementary axes**: what each side uniquely has that the other lacks. This becomes the gap-analysis table.
5. **Rank patterns by effort x value, config-only first.** Each pattern gets: the exact config block or paste-ready code sketch, the result, effort, risk, and its caveat. Include the verification step for config-only patterns.
6. **Substrate-resident adapter seam.** When the integration lands an optional component into a Substrate plane, shape the seam to the Substrate's own declared surface — a duck-typed adapter, not a new contract:

   (a) Identify the surface. Read the substrate's `ExpertGroupRegistry`, `GaPMoE`, `RoutingTrace` and the frame's `declare_contract`/`handle`/`health`/`on_drain`/`justify` surface. The adapter must accept any object exposing that surface — it is a bridge, never a new dependency.
   (b) Run the seam's two-phase test bar (per-module duck-typed unit tests, then a cross-cutting full suite, then a real-Substrate e2e smoke plus the resident routing verifier) — see `references/substrate-integration.md`.
   (c) Live-verify each phase and record the result as-built. A passing suite is the verification of every phase implemented; a red test is a seam, not a headline.

 A pattern whose recommendation is "register X and it just works" is only verified once you have run the handshake the counterparty will run — send the protocol frames a raw probe and record the output (server identity, protocol version, tool/command list). `scripts/mcp_handshake_probe.py` does exactly this for any stdio MCP server (initialize → notifications/initialized → ping → tools/list). Where the counterparty's runtime cannot be stood up locally, say so plainly in the doc — which claims are wire-verified and which remain source-verified — never imply an end-to-end run you did not perform. When a pattern must be proven end-to-end rather than at the handshake, stand the counterparty up for real and drive the actual endpoint — `references/live-counterparty-verification.md` is the recipe (venv on the counterparty's pinned Python, its own token tooling, minimum instances, real calls, process cleanup).
8. **Rust multi-crate workspace integration** — when the seam is a new Rust crate added to an existing Cargo workspace: (a) read the workspace root `Cargo.toml` for `members` and `resolver` settings; (b) add the new crate's path to `members`; (c) reference other workspace crates in `dependencies` using `path` keys with forward slashes and the exact drive letter — do NOT use MSYS-style paths: `browzeit-core = { path = "X:/Projects/Browzeit/browzeit/crates/core" }` is correct, `X:\Projects\...` (backslashes) or `X:/Projects/...\` (trailing backslash) is wrong; (d) the crate name in `Cargo.toml` declares the external name (`browzeit-core`, not `browzeit_core` — the hyphen is part of the name); (e) run `cargo check --offline` from the workspace root; if dependency resolution fails, delete `target/` and `Cargo.lock` before retrying. If the same crate resolves under two paths (a junction/alias plus an absolute path), cargo reports a package collision — use relative paths and regenerate the lock; and a `version.workspace = true` dependency must also be a workspace `member`, or carry a local version. Rust's `cargo` is a native Windows binary — MSYS path translation is NOT applied to its arguments, so the `path` value must be in native Windows path form.
- `references/abp-extension-development.md` covers the AgenticBotPlatform `add_*` hook registry for zero-core-edit integration — the extension pattern that makes most cross-project seams shipable without touching the counterparty's core.
**Multi-repo builds: target dirs, disk, and repo rules.**
- Check free space on the target drive before a long build. A disk-full build is an environment blocker, not a code defect; read the real write error and stop before burning more time. Remove only regenerable build outputs (target dirs, caches); never installed/running binaries, user data, app releases, or VCS metadata. Do not delete `Cargo.lock` merely for space — the Rust integration step's lock deletion is for dependency-resolution failures, not disk pressure.
- Follow the repo's own build rules before choosing a target. A repo's `AGENTS.md`/`CLAUDE.md` can override global environment notes (for example, a rule against drive-root `CARGO_TARGET_DIR`); the repo rule wins. Read the repo's build entry point and target/artifact path; don't assume the global target convention.
- Keep every build/test/selftest/CI stage on the same target. When a build stage uses a custom target dir, pass the same target to test/clippy/selftest/CI and resolve the artifact from that target; assert it exists before running. A hardcoded relative `target/release` can run a stale or missing binary and produce a false pass.
- Handle build sessions explicitly. Poll/kill background builds; a build blocked on a lock or writing outside the allowed target is a configuration error, not a flake. Clean the target and rerun only after identifying the blocker; don't leave builds writing outside allowed paths.

9. **Cover the cross-cutting concerns**: security/trust posture of both sides, a failure-mode contract, a phased sequencing table (phase / pattern / effort / value / prerequisite), and a definition of done against the primary repo's test bar.
10. **Deliver as a doc; commit only with authorization.** Write it to `<primary-repo>/docs/<topic>-integration-analysis.md`. For a pure audit/analysis request, do not commit, mutate, rebuild, or restart services unless the user asks; verification/rebuild/restart may be necessary to establish what works, so state any side effects. Commit with a descriptive message only when the user asks or the project workflow explicitly requires it.
11. **Escalate to implementation only when the user asks for it.** A single audit/analysis request is not authorization to implement; a later explicit "proceed with all" is. If the same integration question returns after the doc exists, the user is signaling that analysis is done — build the top-ranked pattern instead of deepening the doc. Apply the primary repo's full test bar (see `test-driven-development`), wire the seam end-to-end, verify, commit, and update the doc to an as-built record. An explicit "proceed with all" means every unbuilt phase in the plan: implement and live-verify each one, then record them all as-built. Never ship a stub; never restate the problem at greater length instead of implementing. Restating the same analysis at greater length is a tool-call loop, not depth.
12. **Match the codebase's conventions for the new seam.** Before adding a user-selectable backend, check whether the settings/UI layer hardcodes the set of providers — a provider enum tied to the engine's parser by drift-guard tests must be extended in both directions, or the new option is silently unreachable. Also follow the neighboring backends' config convention: if they are env-var-only with no UI settings, adding UI settings for the new one is scope creep.

## Consolidating many sources into one product

Use when the ask is "map every feature of these repos into this project, integrate it, then delete the rest" — several sources of different kinds, not two peers.

1. **Triage every folder before planning.** Use the recipe and rubric in `references/source-triage.md`; for each source record what it actually is, its real interfaces, whether it builds, and whether its own tests assert a constant.
2. **Classify each source** as a real engine, app layer, utility, fake, broken, or reference-only. The class decides the move: engines become backends behind one normalized protocol and are never merged as code into another engine; app layers port or run as sidecars; utilities port; fakes are dropped except for independent data models or harness code; broken sources are excluded unless the fix is smaller than the capability; reference-only is documented, not integrated.
3. **Split the claimed features into three layers** before writing code — engines (mutually exclusive implementations), automation/protocol surfaces (replaceable), product features (portable). Every claimed feature must land in exactly one layer; the mapping table, with a stated reason for anything that does not, is the core of the deliverable.
4. **Define the normalized surface** (session/tab/action/events, or the analogue) before writing adapters; each backend implements or is wrapped behind it, and the API and agent tools speak only that surface.
5. **Integrate app layers as the primary's own routes or services** and verify the counterparty's wire format with a raw probe, not its README. A mock you wrote that returns the same canned response proves nothing.
6. **Verify the unified build and exercise the integration end to end** before any destructive step. A green suite that asserts a constant is not verification.
7. **Gate deletion** on: unified build green, every intended capability exercised, a bootstrap path for each external engine, an outside-repo backup, and a mapping record of what moved where. Then run the deletion/relocation/publication sequence below.

See `references/consolidation-deletion.md` for the deletion/relocation/publication sequence (invariant, verified backup, git removal, workspace-root fix, full test bar, index/remote verification, docs sync).

## Per-tool capability matrix for multi-backend layers

Once several engines sit behind one normalized API, the tool set is a capability contract, not a fixed list:

- Build the matrix before writing adapters: one row per tool, one column per transport, entries `supported` or `unsupported: <reason>`. A transport that cannot do something must make the tool fail with a named unsupported error, never a fabricated result. For a browser-automation surface this is concrete — an HTTP-only transport can navigate and evaluate but not screenshot, so `screenshot` must report the transport limitation, not synthesize an image.
- Test the negative per transport. Every supported (tool, transport) pair gets a real call through that transport; every unsupported pair gets an assertion that the error is the specific unsupported one. A suite that exercises one happy path on one backend tests the abstraction, not the backends.
- Keep the matrix in the repo as the as-built capability map (a doc or a test table), not only in the analysis doc — it is the record of what actually works and the checklist that makes adding a transport force a decision per tool instead of a silent gap.
- Classify errors by cause and keep the mapping stable: unknown/missing target and unsupported action are 4xx with a specific code; a transport that is unreachable is 5xx carrying the underlying error. The client must distinguish reconfigure-from-absence from retry-from-transience, so do not collapse every tool failure into one 5xx.

## Verification gate (prove the seam with a passing machine)

A cross-project seam is claimed verified only when the primary repo's own
test bar runs clean — a narration that a test "should pass" is a promise, not
an artifact. Concretely:

1. **Run the primary repo's full test bar from its root** — `pytest`, or the
   project's declared test command. One green suite (with real fixtures) is
   the verification of every phase you implemented; record the result
   as-built rather than replaying the problem in chat.
2. **Re-read any test file the session touched** before trusting the suite.
   A compaction or a partial edit can collapse escaped newlines into real
   lines, leak a dangling comment, or drop a closing paren — then the file
   fails collection or parses with a missing brace, and the suite is silent
   about the seam. Verify by reading the file back and `ast.parse`ing it;
   a red-test or a syntax error is a hint the seam is not what the doc says.
3. **Disprove dependency-absence assertions, do not assume them.** A sibling
   test that imports a heavy optional dependency (`organism_sdk`) puts it in
   `sys.modules` for the whole pytest process, so a later test's
   `assert "organism_sdk" not in sys.modules` fails even though the module
   under test is clean. Run isolation checks in a subprocess (`python -c`
   child process) so the assertion is unconditional.
4. **Do not use `os.path.abspath(__file__)` inside a `python -c` probe.**
   The `-c` interpreter sets neither `__file__` nor `__package__`; one probe
   crashed with `NameError: name '__file__' is not defined`. Point the probe
   at the project root with `PYTHONPATH` — or run it as a real file passed
   as one `-c` argument — and never derive a path from `__file__` under -c.
5. **Build nested-escaping strings with a raw string and rewrite the file via
   `terminal` + Python, not `patch`.** When a test or probe body contains
   nested escaped quotes, parens, and `\n` sequences, `patch`'s fuzzy
   matcher is too eager and lands on the wrong region (this session lost a
   probe block to escaping twice). Read the file in full, rewrite the
   function in a Python process, `ast.parse` the result as the sanity gate,
   then write. The parser is the gate that catches a collapsed escape
   mid-edit.

## Registry/profile maintenance: harness first

Use when a shared provider/profile registry, mapping, schema, or examples are stale, not consumed by the binaries, or when adding providers/plans/profile keys. The goal is a versioned asset plus a harness that proves the format/mapping, not a doc update.

1. Re-derive the current surface from source/docs/live data: provider IDs, canonical vs internal IDs, endpoints/auth/session headers/plan pricing, profile version, schema constraints, example shapes, mapping action items, and results. Use the provider's own docs for endpoints/auth/session headers; never guess a base URL or plan price.
2. Update the versioned assets together: registry header/profile format, JSON schema, examples, free-detection rules, mapping/action items/results, `VERSION`, and `CHANGELOG`. Add current providers/plans with exact endpoints/auth/session requirements/notes; keep the schema permissive enough for real keys (wildcards, provider/live prefixes) while still rejecting invalid values.
3. Add a validation/round-trip harness as a failing test first (TDD). Cover: registry version/required fields/duplicate IDs; valid examples and invalid profiles rejected; internal↔canonical normalization in both directions; export/import preserves per-model visibility, wildcards, empty profiles, and free-only flags; unknown providers skipped with warnings; large profiles (hundreds of entries) round-trip under a stated time bound; free-detection rules; schema accepts the real positive shapes while keeping negative cases.
4. Run the harness and CLI until green. If the schema/validator rejects valid real data, treat it as a spec gap: fix the schema/validator and add the positive case; keep the negative cases; do not delete valid cases or weaken assertions to get green. If the harness itself is broken (missing setup, wrong assertion case, stale artifact), fix the harness; classify before changing production.
5. Version and commit: if the shared repo is not a VCS, initialize it, add caches/build ignores, set a local commit identity if needed, and commit source/tests/docs locally with a descriptive message. If the repo/handover says pushes/merges need the owner's go or there is a current hold, do not push/merge; report the local commit and the remaining decision. Record HEAD/status and the harness results.
6. Update the docs/README/mapping/action items/results with the harness output and a scope note: assets/format/mapping verified vs live app↔hub/app↔app wiring still open. Do not claim live integration from the harness alone.

## Scratch instance discipline (never the owner's live service)

When validating a hub/app/backend that is already running for the user:
1. Stand up a scratch instance with its own `--home`/data dir and a free port; copy a real
   model/input into it rather than relying on the owner's data.
2. Read the real URL/port/token from the instance's control/config file or a fresh start;
   do not assume a `--port` flag exists or that the old port still owns it.
3. Run the smoke/integration probes against the scratch instance (negative auth, streaming,
   non-destructive ops, a real text model). Never restart, rebuild over, or write to the
   owner's live service unless the user asks.
4. Clean up the scratch process/home/build outputs when verification is done; keep the
   working source commits. A scratch instance is not a release artifact.

## Always-on rules (this user)

- Exhaustive depth, never a summary: exact line numbers, function signatures, request/response JSON shapes.
- Paste-ready config and code blocks over prose descriptions of what to do.
- Every claim verified by reading code; docs are leads, not evidence.
- Honest effort estimates; mark optional phases explicitly and say which to do first.
- Include the failure-mode contract. This user's codebases enforce "report the failure, never fabricate a plausible-looking reply" — every integration path must honor it, and the doc must say so.
- **Cross-project identity normalization.** When two of the user's apps exchange provider/model state, the import direction MUST normalize provider IDs through the shared mapping — always normalize on import: Agentic Workbench `nous` → KotMoE `nous_research`, `opencode-zen` → `open_code_zen`, `opencode-go` → `open_code_go`, `xai` → `grok`. Export must read the actual model-visibility state; import must apply real state. Neither direction returns hard-coded success. If a referenced registry method does not exist, that is a failure the analysis must record, not paper over.
- **Analysis-only default.** For a pure audit/analysis request, deliver the analysis and phased plan; do not commit/mutate/restart by default. Rebuild/restart only when needed to verify what works, and state side effects. An explicit "proceed with all" means implement every phase and live-verify each one.
- **Full implementation, no stubs; verification-first with working artifacts.** "Proceed with all" means implement every phase and live-verify each one — never ship a stub, never stop after drafting. Zero tolerance for errors; a codebase that fails to build or its own test bar is a bug to fix, not a headline to repeat.
- **Destructive consolidation runs as one approved sequence.** Once the user approves the migration/deletion plan, execute backup → relocate → build/test → delete → verify → publish without pausing for each step; report at the end. Pause only when a decision changes the deletion set or the build is red.
- **Desktop GUI convention.** A "desktop GUI" is a native pywebview/WebView2 or Tauri shell around a backend — never a browser dashboard. The GUI manages the agent; it does not render the browser's chrome.
- **Generative UI convention.** The GUI must let agents create, modify, and optimize UI components in real-time (add buttons, change layouts, generate themes). "Next generation GUI" means UI as data, not static HTML.
- **Provider concurrency pattern.** Fetch provider APIs concurrently with tokio::spawn; include a circuit breaker (5 fails, 60s) and an LRU cache (50 entries, 5-minute TTL) for resilience.

## Pitfalls

- **Re-pull the other repo before writing.** A same-day merge added an entire learning-router subsystem that reshaped the whole recommendation after the first draft was written.
- **Check each seam's direction before recommending it.** One project exposed no OpenAI-compatible chat server, which turned the obvious "point X at Y" suggestion into a different pattern entirely — the analysis would have shipped a broken plan without that check.
- **A re-ask of the same question is a depth signal, not a repetition request.** Add implementation-level detail — exact signatures, wire formats, paste-ready code sketches, test plans, decision tables — do not restate the same analysis at greater length. A *second* re-ask after the doc exists means analysis is finished: implement under the repo's test bar and update the doc to an as-built record — and an explicit "proceed with all" means every unbuilt phase in the plan, each live-verified, not the top-ranked one alone.
- **When `write_file` refuses an overwrite with the stale-file guard** despite a full prior read, write the new content to a temp sibling filename and replace via shell `mv`; do not loop re-reads.
- **The edit pipeline can redact a bare type identifier to `***` on disk.** When a patch *redeclares a typed field* (e.g. `val x: String = ""`), the secret-masker may write literal asterisks in place of the type name — the tool reports success and the file is syntactically broken. After any edit that redeclares a field, verify the written bytes (`sed -n '<n>p' <file> | od -c`) before building; a grep for the type name shows `***` where the token should be. Fix with `perl -pi -e 's/: \*\*\*/: String/'` (or the correct type) rather than another patch round-trip. A KSP/javac failure at the redeclared line with "Function declaration must have a name" is the signature.
- **Check whether a recommended config file is git-ignored or missing from a fresh checkout** before prescribing its placement — a snippet aimed at a file the repo deliberately excludes (provider/key-bearing configs usually are) needs a different placement note than one that exists in every clone.
- **Bidirectional seams deadlock.** When both sides gain a backend that calls the other (A→B and B→A), one user turn can traverse both directions and each side blocks on the other's in-flight request — the call hangs with no error at all. Enforce one routing direction per app instance, and write that rule into the doc as an operational constraint.
- **Poll async queue-style IPC by content identity, never by count.** A send that returns `queued: true` replies later; wait for a *new* last message by comparing content, not by watching the message count grow — a counterparty whose transcript resets between sessions makes a count-based wait never fire, and the seam looks broken when it is not.
- **Isolate inter-dependency assertions.** `sys.modules` is shared across a pytest process. A sibling test that imports a heavy optional dependency (`organism_sdk`, for example) puts it in `sys.modules` for the whole session, so a later test's `assert "organism_sdk" not in sys.modules` fails even though the module under test is clean. Each isolation check must run in its own interpreter (a fresh subprocess), not in the same session process.
- **`__file__` is not defined under `python -c`.** The `-c` interpreter sets neither `__file__` nor `__package__`. Compute probe paths from the environment (`os.getcwd()` or `PYTHONPATH`) — one early probe here crashed with `NameError: name '__file__' is not defined`. Run multi-line probes as a real file passed as a single `-c` argument, or avoid `__file__` entirely.
- **Prefer a Python rewrite through `terminal` over `patch` for nested-escaping edits.** When the content to change contains escaped quotes, parens, and `\n` sequences, `patch`'s fuzzy matcher can fail or land on the wrong region. Read the file in full, rewrite the function in-process, `ast.parse` the result as the sanity gate, then write. The parser is the gate that catches a collapsed escape mid-edit.
- **Re-verify after a compaction-era restructuring.** A compacted write can collapse `\n` escapes into real newlines, leak a dangling comment, or drop a closing paren, making a test file fail collection or parse as missing-brace. Before trusting a suite whose test file was touched by the compaction, read it in full (offset/limit pagination is not a full read) and parse it; reconcile the test file before trusting its green results.

- **Never `git add -A` across nested checkouts without checking for gitlinks** — git records a nested repo as a gitlink (mode 160000), so the outer clone gets an empty submodule with no URL: a broken product, not a merged one. Vendor the content or exclude it, and back up each `.git` before removing it.
- **A Windows reserved filename aborts the whole index build** — `git add -A` dies on `nul`/`con`/`prn` because git cannot represent the name, so one stray 0-byte file blocks every path. Move it aside and re-stage; do not skip it silently.
- **Two paths to one directory break Cargo's lockfile** — a junction/alias plus an absolute path makes the same crate appear twice and cargo refuses with a package collision; use relative paths and regenerate the lock.
- **Axum 0.7 uses `:id`, not `{id}`** — the 0.8 syntax compiles and simply never matches, so the route 404s while the router looks correct; check the axum major before writing path params.
- **A green self-test can be vacuous** — if the code returns a hardcoded success and the test asserts that constant, it proves nothing; drive the real protocol or an independent probe and check observable behavior.
- **Deletion is the last step, gated on a bootstrap and a verified backup** — never delete the only copy of a real engine before a documented install/build path exists, or the integration gap becomes a lost capability. Verify the archive with `ls -lh` and `tar tzf | wc -l`, keep it outside the repo until the build passes, and after deleting check `git ls-files` for the old prefixes — a bare `rm` leaves tracked paths in the index while the working tree looks clean.
- **A member with its own `[workspace]` is a second root.** Listing it in the parent `members` fails with "multiple workspace roots found in the same workspace"; remove the redundant parent manifest or run with `--manifest-path <member>/Cargo.toml`. A green member build is not proof the consolidated root builds.
- **'Moved' is not 'ported.'** Relocating a folder under a new name keeps its old code and internal names; mapping a capability means the consolidated code now serves it. Record moved/ported/dropped per source, and do not describe a move as an integration.
- **'Purely' needs an exact invariant.** Decide whether it means no old top-level folders, no old paths in the index, or no historical strings, and verify that command. A clean top level can still leave old names in moved docs and manifests; state which invariant you met.
- **Stale docs outlive the deletion.** After moving/removing folders, grep the README and docs index for old paths; the quick start is part of the deliverable.
- **Read the live backend's create/tab contract before writing the adapter.** HTTP automation backends often require session identity fields and reject non-HTTP schemes; a client validated against a mock fails on the first real create. Probe the create endpoint with the identity and a real http(s) URL, then the read/snapshot endpoint, and use a supported initial URL when the backend blocks about:blank.
- **Doc currency/HEAD.** Record each repo's HEAD, worktree status (dirty/untracked), and the date/commit of each doc. A stale gap-analysis/STATUS is historical, not current; verify claims against code/tests/build/runtime, not the oldest register. Do not let a stale register override a current test or build.
- **Uncommitted WIP/installed older binary.** A dirty/untracked tree and an installed/running binary older than HEAD is not "shipped." Commit/test/build/install/restart before claiming; record the artifact path/version/source revision. A locked running exe requires stop/rebuild/selftest/restart; don't claim the new build until the artifact is current.
- **Shared provider/profile repo.** If the shared repo is not a VCS/workspace, is stale, or is not consumed by the binaries, that is a wiring/versioning gap; update/version it and live-verify export/import/identity. Don't claim cross-app integration from docs alone.
- **GUI surface parity/source/artifact.** When a repo has an untracked native GUI source and a tracked Tauri/React reference GUI, inventory the running artifact vs tracked source; a feature in one GUI and absent in another is a parity bug. Decide the canonical surface, commit/build/verify it, and update docs. An untracked native GUI is a release/version-control gap even if a binary runs.

- `systematic-debugging` — when an integration path fails in practice (4-phase root-cause discipline)
- `test-driven-development` — the test bar every new backend/seam must meet before it ships
