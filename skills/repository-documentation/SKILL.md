---
name: repository-documentation
description: Produce complete repo documentation sets; verify first.
version: 0.1.0
tags: [documentation, repository-maintenance]
related_skills: [verification-first-development]
---

# repository-documentation

Class-level skill: produce a complete, coherent documentation set for a repository, and verify that set against the repository's own checks before reporting it done.

## When to use
- The user asks for "complete, proper documentation" for a repo (PLAN, SPEC, TODO, AGENTS.md, HANDOVER, CONTRIBUTING, SECURITY, CHANGELOG, docs/adr, etc.).
- Any task whose deliverable is a documentation set, not a code change.

## Procedure (in order)
1. **Scope the state.** Read the repo: branch and clean status (git status), recent commits (git log), manifest (pyproject.toml / package.json / go.mod), README, and any pre-existing PLAN / SPEC / TODO / AGENTS / HANDOVER / docs/adr files. If a set already exists, extend it; do not duplicate it.
2. **Verify the artifact first.** Run the project's own checks before describing it: unit suite, static/type checks, format target. The docs must describe what is actually there and green.
3. **Pick the set.** Approve a target file set consistent with the class. For a repo deliverable the canonical set: PLAN.md (status / vision / goals / architecture / phases), SPEC.md (CLI schema / data model), TODO.md (prioritized backlog with acceptance criteria), AGENTS.md (agent conventions), HANDOVER.md (onboarding), CONTRIBUTING.md, SECURITY.md, CHANGELOG.md, docs/adr/ (index + one file per decision). If the repo's conventions differ, keep the structured core (status, goals, checks, verification by the project's own commands) and prune only what the repo does not use. If the repo already keeps a dated progress/handoff log, that log is its plan and handover — extend it with one dated entry per completed step (what was verified, with the actual numbers) instead of inventing a parallel PLAN/HANDOVER set.
4. **Write.** Ground every claim in files you actually read. Describe behavior, not vibes. Each doc earns its place in the set; do not repeat the same content across files.
5. **Verify the set.** Run the structural checks in references/verification-checklist.md and re-run the project's own checks one final time; confirm the docs' claims (e.g., test counts, packaged assets, installed entry points) match actual output. If the docs claim a build/install/CLI or release artifact, build it, install it in a clean environment, and smoke the installed entry point/server before repeating that claim; source-only tests do not prove a distributed artifact.
6. **Report.** State what exists now, what is verified, and what is left (pending items with status). Do not claim done without the run behind it.

## Always-on rules (standing user preferences for this class)
- "Properly proceed with all in order" = full implementation, no stubs, verification-first. The deliverable is a working artifact backed by real tool output, never a description of one.
- Docs describe real state including gaps (submodules not initialized, tests that are mock-only, CI absent, open items in TODO) — do not gloss over them.
- Describe mechanisms timelessly ('a pool in probe mode registers…'); state claims expire within the same task when a flip lands, so update them in the same commit as the transition that changes them.
- Concise prose; each doc earns its place in the set.

## Pitfalls
- **Never lint markdown with an AST parser (ast.parse, etc.).** AST is for code; markdown passes through it as one giant false token and reports fake "errors" (em-dashes, fences). Verify markdown structurally (fence balance) instead.
- **Never claim something is done without running the project's checks and matching the reported numbers to actual output.** If the docs' claims do not match the run, the docs are wrong.
- **For multi-line Python in the terminal, prefer a heredoc** ("python - <<'PY' ... PY") **over** "python -c" **with embedded quotes.** Bash rewrites single-quoted -c strings and $ expansion corrupts them.
- **Taking over another agent's half-finished work: re-derive state, do not inherit conclusions.** The prior agent's progress log is a dated claim, not ground truth — check working-tree status/diff for uncommitted work, re-run the relevant suites, and confirm any live-service claim from at least two independent sources (process list, the service's own status endpoint, and the external system's view, e.g. `gh api` runner registrations) before building on it or reporting it. A pid or a log line alone is stale evidence.
- **After a mode/config flip, poll the external system, not just local status.** Local status can report the new mode while re-registration is still in flight (stale sessions, label changes not yet visible upstream). Declare the switch done only when the external view agrees.
- **Grep for referenced-but-missing docs.** Config comments and progress logs often name files that were never written (a rationale doc, a runbook). A referenced missing doc is a defect to close, and the referencing text usually defines its required contents — write that file rather than a generic canonical set.
- **When the application rewrites its own config file, prove semantic equivalence before restoring comments.** Serializers drop inline comments and make loader defaults explicit; compare parsed structures (e.g. tomllib) between the rewritten file and your commented version. If the only differences are defaults the loader supplies on load, the commented file is load-equivalent — keep it.
- **Native Windows tools do not see MSYS paths.** `python`/`gh`/`cargo` invoked from git-bash cannot open `/tmp/...` written by the shell; pass native paths (`cygpath -w "$TMPDIR/file"`) or paths under the workspace when handing files between the shell and native programs.
- **Do not retry a blocked write to a protected root instruction file through another path.** If a requested root file such as `AGENTS.md` is blocked by a protected-file/approval flow, create a clearly labeled working copy under `docs/` and report the blocker; using terminal/`execute_code` to bypass the block is not a workaround.
- **A green source suite does not verify distributed claims.** Build the wheel/sdist, install the artifact in a clean virtual environment, and smoke the installed version/entry point/server (including packaged GUI/static assets) before documenting a release or install claim.
- **Never overwrite a status/progress file from a partial read.** Read every page first; for status flips, use targeted patches so a stale-write refusal cannot discard unrelated edits. A full rewrite is appropriate only after a full read.

## Support files
- references/verification-checklist.md — structural verification procedure for a documentation set (fence balance, link integrity, claim vs. actual, packaged claims, blocked requested files, no stub declarations, current-state honesty).