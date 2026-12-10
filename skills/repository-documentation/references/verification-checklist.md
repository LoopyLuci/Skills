# verification-checklist

Structural checks that a documentation set must pass before delivery. Run in order; each item is reusable across docs sets.

1. **Fence balance.** Every ``` opens and closes (count both, they must match); no unclosed code blocks. Use a balance check with a real parser/language, never ast.parse on .md.
2. **No stub declarations.** No "not implemented", "TODO", or "placeholder" claims that describe the final deliverable as unfinished, unless the doc is explicitly a partial plan.
3. **Cross-reference integrity.** Hyperlinks and file paths referenced in the docs exist. Relative paths resolve from the repo root.
4. **Claim accuracy.** Numbers in the docs (test counts, exit-code semantics, file counts, schema ids) match the actual run. Re-run the project's checks and diff the claims against the output.
5. **Current-state honesty.** The docs state what is not present: submodules not initialized, tests that are mock-only, CI absent, open items in TODO. A doc that describes only the good parts misleads.
6. **Set completeness.** The canonical set is present (unless a documented exception exists), each file names its role, and the docs cross-reference each other.
7. **No incident artifacts.** No dates, ticket IDs, PR numbers, or quoted user text as content. Rules stand without the incident behind them.
8. **Packaged claims.** If the docs claim a build, install, CLI, or release artifact, run the package build, install the artifact in a clean environment, and smoke the installed entry point/server (version, health, and a real job or a documented equivalent). Confirm GUI/static assets are included in the artifact. Source-only tests and a green source suite do not prove a distributed claim.
9. **Blocked requested files.** If a requested root file (for example `AGENTS.md`) is blocked by a protected-file/approval flow, do not retry through another path; create a clearly labeled working copy under `docs/` and record the blocker in the handoff.