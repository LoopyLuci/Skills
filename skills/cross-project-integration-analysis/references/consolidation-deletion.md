# Consolidation deletion sequence

Run this after the deletion gate passes (green build, every intended capability exercised, bootstrap path for each external engine, mapping record). Verify after every step.

1. **State the deletion invariant as a command.** Decide what "purely <primary>" means — no old top-level folders, no old paths in the git index, no old workspace manifest, or no name anywhere — and write the check, e.g. `git ls-files | grep -E '^(old1|old2)/'` must print nothing. Do not claim the invariant until that command is empty after the commit.

2. **Back up outside the repo and verify the archive.** `tar czf /path/outside/repo/pre-merge.tar.gz --exclude='*/.git' --exclude='*/node_modules' <sources>`, then record `ls -lh` and `tar tzf ... | wc -l`. An unopened archive is a hope. Keep it outside the repo until the consolidated build passes and the user confirms; it is not a project file.

3. **Relocate before deleting.** Use `git mv` so history follows the code; move each old top-level folder to a primary-named path and rename components whose old names are the problem. Update imports and package names. For every removed path, record whether its code was moved, ported, or dropped and where; a move is not a port.

4. **Remove with git.** `git rm <path>` for tracked files; `git rm -f <path>` when the file has local modifications (plain `git rm` refuses). A bare `rm -rf` leaves the path in the index until staged, so the working tree can look clean while the old project is still tracked. Stage with `git add -A` and inspect `git status`.

5. **Fix the build entry point before testing.** Removing a root `Cargo.toml` or adding a member changes which manifest is the workspace. A member with its own `[workspace]` table is a second workspace root; the parent must not list it as a member, or `cargo test --workspace` fails with "multiple workspace roots found in the same workspace". Run the command the repo actually uses (`cargo test --manifest-path <member>/Cargo.toml --workspace`) or flatten the workspaces.

6. **Run the full test bar from the real entry point.** A member-only run is not the consolidated build. Fix every failure, including doctests, and rerun until exit 0; record the counts.

7. **Verify the index and the remote.** After committing: `git ls-files | grep -E '^(old1|old2)/'` must be empty, `git status` clean, and `git log -1` equal to `origin/main` after push. If privacy was required, `gh repo view <owner>/<repo> --json visibility` must show `PRIVATE`. A clean local tree is not a pushed repo.

8. **Update the README and docs index.** Grep them for the old top-level paths and replace them with the new layout; a quick start pointing at a deleted folder is a broken deliverable.
