# Source triage and the deletion gate

Use when several source folders are being merged into one project and you must decide what is real before writing code or deleting anything.

## Inventory that produces evidence

- Size and shape: `du -sh` each folder; count files by extension; list manifests and entry points (`package.json` scripts, `Cargo.toml` members, `pyproject.toml`, `bin/`).
- Build each candidate in its own workspace with its own declared command. Record the exact command and whether it compiles clean, with warnings, or not at all.
- Run that repo's own test command, then read what the assertions actually check. A suite that asserts a constant the code returns is not evidence of behavior.
- Read the README only as a list of claims to verify, not as the capability list.

## Classification

| Signal in the code | Class | Move |
|---|---|---|
| Real engine dependency (V8, Gecko, WebKit, Chromium, C++ engine) plus real protocol/network/render paths | Real engine | Backend candidate. Wrap behind one normalized API; never port into another engine. |
| Real service or app: routes, persistence, auth, state | App layer | Port, or run as a sidecar behind the primary's API. Verify the wire format with a raw probe. |
| Real utility only: SDK, test harness, build scripts, deployment manifest | Utility | Port the utility; leave the rest. |
| No engine dependency; returns canned results; hardcoded success; placeholder assets | Fake | Drop the fabricated surface. Reuse only genuinely independent parts (data models, harness, docs). |
| Builds only after large fixes, or the fix exceeds the capability | Broken | Exclude; record why. |
| No automation protocol in scope | Reference | Document; do not integrate. |

## Fake-detection passes

- Grep for `todo!`, `unimplemented!`, `not implemented`, `placeholder`, `mock`, `fake`, `1x1`, and hardcoded success paths.
- For each claimed interface, read the handler and ask: does the response depend on the request? If not, it is simulated.
- Exercise it once with a real payload from a real client. A response that ignores the payload is visible immediately.
- Check whether the repo's own tests would fail if the fake behavior were removed. If not, the tests are vacuous.

## Deletion gate (all must hold)

- [ ] The unified build passes from the final tree with the source folders removed, or a bootstrap fetches them.
- [ ] Every intended capability has an exercised path: a real backend or a tested, documented substitute.
- [ ] Each external engine has an install/build path with version and license notes.
- [ ] A backup archive exists outside the repo for anything deleted that is not represented in the new tree; verify the archive lists the expected files.
- [ ] A mapping record says what moved where and what was dropped and why.
- [ ] No secrets, private keys, or local certificates are committed; build artifacts are excluded.

## Backup before destructive moves

Archive outside the project root, verify the archive's file list, then move or delete. Never delete a source folder that is the only copy of a real engine before its bootstrap path exists.
