---
name: qemu-vm-streaming
description: "Use when streaming a QEMU VM or diagnosing a frozen guest."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [qemu, vnc, rfb, streaming, websocket, whpx, guest-input, vm-debug]
---

# QEMU VM streaming and guest control

Run a local QEMU VM (Windows/WHPX or Linux/KVM), expose its display over a
WebSocket streaming bridge (RFB capture + QMP screendump fallback, token auth),
inject keyboard/mouse into the guest, and tell a LIVE guest apart from a FROZEN
or PAUSED one. The hard part is not starting the VM — it is proving the guest
is actually alive and consuming your input, because a frozen VM and an idle VM
can look identical in a screenshot.

## When to Use

- Launching a local QEMU VM and exposing its display over a WebSocket bridge
  (RFB capture with QMP screendump fallback, token auth).
- Injecting keyboard/mouse into a running guest.
- A VM screen is static and input/VT-switch appears not to work — you must tell
  a live idle desktop from a frozen or paused guest before blaming the bridge.
- Debugging a bridge that connects RFB/QMP and attaches a client but streams no
  frames after input.

## Order of work

1. **Clean slate before any test.** Stale QEMU/bridge processes hold ports and
   silently serve frozen frames, which masquerades as a broken bridge or guest.
   Kill by port owner AND by name, then verify the ports are actually free:
   ```bash
   for port in 4444 6000 5930 8445; do
     for pid in $(netstat -ano | grep ":$port " | awk '{print $5}' | sort -u); do
       taskkill /F /PID $pid
     done
   done
   taskkill /F /IM qemu-system-x86_64.exe 2>/dev/null
   pkill -f streaming_bridge.py 2>/dev/null
   sleep 5   # let sockets/time-wait clear
   ```
   The port owner is authoritative — a PID you guessed from an earlier parse may
   be gone while a stale bridge still owns 8445. Always re-check with
   `netstat -ano | grep :8445` before starting a new bridge.

2. **Launch fresh and wait for a real desktop, not just "running".** Poll
   `screendump` brightness; require non-black AND pixel-stable across ~3s (an
   idle desktop is static, so stability alone is expected — brightness > ~30
   plus a stable frame means it booted). Boot takes ~60-90s under WHPX.

3. **Start the bridge with a FIXED token** so you control auth and it owns the
   port: set `VMHARNESS_BRIDGE_TOKEN=<token>` (otherwise the bridge generates
   and prints one, and you can't reproduce the client). Confirm 8445 is LISTENING
   and the log shows RFB connected (e.g. 1280x800) **and** QMP connected — but
   "client attached" does NOT prove a live stream (see pitfalls).

4. **E2E with a binary-aware WebSocket client.** Receive frames and hash them;
   handle binary frames separately (see pitfall). Baseline a few seconds, send
   input through the bridge, then grab again and compare hashes. A live guest
   that reacts will produce new frames after input; a frozen one produces none.

5. **Prove input liveness with a kernel-level action, not frame counts.** Send a
   VT switch (HMP `sendkey alt-f2`) and pixel-diff the screendump before/after.
   On any live Linux the VT switch MUST change the display. Then also try a
   printable key and a pointer move. Only a pixel diff proves a change — frame
   counts do not (an idle desktop legitimately re-sends identical frames).

6. **When input does nothing, run the liveness fork** (see
   [references/guest-liveness-fork.md](references/guest-liveness-fork.md)) to
   separate: guest frozen after boot vs. input device missing vs. VM paused vs.
   bridge/transport problem. Do not conclude from screenshots alone.

## Always-on rules

- **Verification-first, measured not asserted.** This user demands working,
  verified artifacts over analysis. Run the real path (launch, bridge, client,
  input) and report what you measured (frame counts, pixel-diff results, CPU
  trend), not that it "seems solid". No stubs, no plausible-looking output.
- **Never pause/reset the guest while diagnosing.** A paused VM is
  indistinguishable from a frozen one (same static frame), and a reset can leave
  the guest black/failed. The streaming bridge is contractually forbidden from
  changing run-state — verify run-state yourself via QMP `query-status` before
  blaming input. If status is `paused`, that is your answer, not a bug.
- **Kill stale processes by port owner, then by name.** A stale bridge on 8445
  serves 0-1 frozen frames and masks the real guest/bridge behavior; a stale QEMU
  can close its QMP socket (refused connections). Clean before every test.
- **Prove liveness with kernel-level input + pixel diff + CPU trend + run-state,
  never frame counts or a single screenshot.** An idle desktop is static; a
  frozen guest is static AND ignores input AND spins CPU AND may not recover
  from reset. Only the combination distinguishes them.

## Credential harness, autostart, and guest SSH recovery

A harness that must own the VM lifecycle and credentials keeps every secret in its encrypted store and reads it at runtime — never a static hash as the source of truth, never a plaintext credential in the repo or a launcher. The reinstall/seed build is **store-driven**: read root + user from the store, hash them, build, and verify the seed (see [references/store-driven-seed-build.md](references/store-driven-seed-build.md)). The autostart launcher must exit 0 only when the runtime actually passes — poll with a verify-retry loop, because a single post-boot verify can hit a boot-timing false-negative and exit 1 on a healthy VM — and resolve the repo path from the script, not a hardcoded drive. For no-elevated logon autostart use a Startup-folder shortcut; `schtasks /create` needs elevation and is denied otherwise. When SSH to the guest gives no banner after a clean boot, that is the guest's sshd/firewall (or a stale hostfwd on the running instance), not the streaming bridge — recover it via an interactive TCP serial console (see [references/guest-console-automation.md](references/guest-console-automation.md)).

## Pitfalls

- **Do not `json.loads` a WebSocket frame that may be binary.** A binary frame
  makes `json.loads` raise and, if inside a receive loop, silently breaks it and
  yields a false "0 frames" — the bridge was streaming fine. Handle
  `bytes`/`bytearray` frames separately and only parse JSON text as control
  messages. This produced a false negative in testing.
- **Do not use frame counts to prove input works.** A static/idle desktop and a
  frozen guest both yield few/zero new frames if nothing changes. A live idle
  desktop can also re-send identical frames. Use pixel-diff of screendumps and
  input liveness (VT switch) instead.
- **Do not conclude "bridge broken" from "0 frames after input" without checking
  guest liveness.** The bridge can connect RFB/QMP and attach a client while the
  guest is frozen (no display updates → no new frames). The bridge being
  connected and the guest being frozen are different failures; attribute the
  problem to the guest first when input does nothing and CPU climbs.
- **QMP `send-key` quirks (this build):** the `hold_time` parameter is rejected
  (`Parameter 'hold_time' is unexpected`) — omit it. Use HMP
  `human-monitor-command sendkey <combo>` for combos like `alt-f2` (atomic
  press+release). QMP `send-key` wants a `keys` array of qcode entries, not
  `data`; qcode names differ from HMP names (e.g. `lctrl` is not a valid `data`
  value) — see [references/qemu-input-quirks.md](references/qemu-input-quirks.md).
- **A static screen with climbing CPU and no input response is a HUNG guest, not
  an idle one.** Idle desktop CPU is low and flat; a spinning guest climbs steadily
  and ignores even kernel-level input. Treat that as guest-side unless the fork
  shows otherwise.
- **USB pointer vs keyboard are separate devices.** `usb-tablet` handles pointer;
  keyboard needs a keyboard device (default PS/2 exists unless `-nodefaults`, or
  add explicit `usb-kbd`). To rule out a missing keyboard, add one explicitly and
  retest — if input still fails with an explicit keyboard, it is not a device
  config issue.
- **A closed SSH port to the guest is not proof the guest is frozen** — it could
  mean no sshd. Use it as one signal combined with input liveness and CPU, not
  alone.

## Verification

Test against the live VM, headless, with no mocks: launch, start bridge, connect a
real WS client with the token, send input, and assert on pixel diffs and frame
hash changes — not on "did not crash". Measure CPU trend with
`powershell -Command "(Get-Process -Id <qemu>).CPU"` over several samples
(climbing = spinning, flat/low = idle). Report measured values.

## References

- [references/guest-liveness-fork.md](references/guest-liveness-fork.md) — the
  decision recipe: pixel-diff, CPU trend, self-repaint, explicit-keyboard fork,
  SSH banner, run-state, and the interpretation table for frozen vs idle vs
  paused vs bridge/transport.
- [references/qemu-input-quirks.md](references/qemu-input-quirks.md) — HMP vs QMP
  sendkey naming, hold_time rejection, alt-f2 VT switch, usb-tablet/usb-kbd/ps2
  device roles, -nodefaults, and which command to use for combos vs single keys.
