# Native egui console (Rust daemon GUI)

When the daemon is Rust and the user wants a real desktop app — native window and
widgets, no webview/HTML shell. egui via eframe renders its own widgets in a native
Win32/X11 window, compiles to a single static exe, and responds to synthetic
clicks/keys (unlike WebViews, which often ignore them) — plan verification around
that: launch, screenshot the window, drive keyboard navigation, screenshot again.

## Architecture

- Keep the GUI a second client of the daemon's existing client library (e.g. the
  core crate's API client) rather than re-implementing HTTP: endpoint/token
  discovery then matches the CLI exactly, tokens are re-read per call (rotation
  needs no GUI restart), and the token never enters the UI.
- Every fetch and control action runs on a worker thread; the UI thread only
  polls a channel. Pattern that works: one multi-thread tokio runtime owned by the
  app; per request, spawn a std thread that `block_on`s the client call via the
  runtime handle and sends the result over an mpsc channel tagged by kind
  (status / secondary batch / op-done). Per-kind busy flags disable controls
  while in flight; results surface as toasts, not modals.
- Batch secondary panels (config, jobs, events, interfaces, runner list) into one
  sequential worker fetch; status polls on its own shorter timer (settings-driven,
  e.g. 2 s status / 10 s secondary). Show a diagnostic strip of individual verdicts
  (token file present, daemon reachable, supervisor state, healthy slots, config
  problems) instead of one boolean — each chip is separately actionable.
- Destructive operations go through one confirm-modal helper (checkbox gate +
  Confirm/Cancel, Esc cancels) driven by a settings toggle. The UI gate is UX
  only: the daemon must still enforce confirmation server-side on every interface.
- Persist settings as one JSON file in the app data dir (load with
  `unwrap_or_default`, save via tmp+rename on change): refresh interval,
  auto-refresh, theme, confirmations toggle, endpoint override, last page,
  per-page filters, window size (debounced from viewport inner_rect). Offer an
  explicit reset-to-defaults button that preserves window size.
- Layout: sidebar nav (selectable buttons, selected page highlighted) + top bar
  (page title, neutral Ready/Starting... pill, supervisor line, Refresh) +
  scrolling central panel. KPI cards in a 3-column `Grid`, not a wrapped row of
  many cards (wrapped rows overflow the window edge before they wrap); sparkline
  gets its own full-width row (allocate_exact_size + painter line segments).
  Tables via `Grid::striped` with explicit placeholder rows; never a bare empty grid.
- Shortcuts: F-keys per page, F5/Ctrl+R refresh via `ctx.input(key_pressed)`;
  skip shortcuts while a confirm modal is open.

## egui/eframe 0.38 API gotchas

- Depend on `egui` directly as well as `eframe` (same version): referencing the
  `egui::` crate path everywhere fails to resolve via eframe alone.
- The app trait method is `fn ui(&mut self, ui: &mut Ui, frame: &mut Frame)`
  (not `update`); `run_native`'s creator returns `Result<Box<dyn App>>`. Panels
  (`Panel::left/top`, `CentralPanel`) take `&mut Ui`, not `&Context` — call
  `ui.ctx()` inline at each use site instead of storing a `&Context` across panel
  calls (the stored borrow conflicts with the panels' mutable borrows).
- `Panel::left(...).exact_size(w)` fixes sidebar width (`default_width` is gone).
- `CreationContext::egui_ctx` is an owned `Context` — pass `&cc.egui_ctx`.
- `egui::Id::new` is deprecated: use `Id::unique(source)` (deterministic hash of
  the source, stable across frames) for floating areas/windows.
- `DragValue` has no `desired_width` in 0.38 — drop it; width follows content.
- `ui.put(rect, widget)` needs a `Rect` and a real `Widget`; draw floating text
  with `painter.text(pos, Align2::CENTER_CENTER, ...)` instead.
- `ComboBox::from_id_salt(...)` with `selectable_value` for option lists.
- `cargo fmt --all` then clippy `-D warnings` catches the usual suspects in this
  code shape (redundant closures `.map(|x| f(x))`, derivable Default impls,
  useless `format!("{}", x)`); fix them rather than allowing.

## Verification

- Launch the installed exe, confirm window title/responding, capture the window
  (list windows → capture by pid+window_id → vision-analyze the screenshot):
  assert rendered values (slot rows, counters, badges), not just "did not crash".
- Drive one navigation key (e.g. F3 to Jobs) and re-capture to prove page
  switching renders live secondary data.
- Reopen the app after changing a setting to prove persistence round-trips.
