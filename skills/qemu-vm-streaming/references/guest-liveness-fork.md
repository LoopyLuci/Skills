# Guest liveness fork: frozen vs idle vs paused vs transport

Use when a VM's screen is static and guest input (VT switch, typing, pointer)
appears not to work. A screenshot alone cannot distinguish these — a live idle
desktop and a frozen guest both look static. Run the checks below in order and
read the interpretation table. Each check is a concrete command, not a guess.

## Checks (in order)

1. **Run-state via QMP (not the bridge).** The streaming bridge never changes
   run-state; a paused VM looks frozen. Query directly:
   ```python
   await qmp.send("query-status")   # expect {'return': {'status': 'running'}}
   ```
   If `paused`, that is the answer — resume or restart the VM, do not debug input.
   If `running`, continue.

2. **Pixel-diff a screendump over time with NO input (self-repaint).** A live
   desktop may still be fully static (no animation), so this is weak alone — but
   a truly frozen frame is byte-identical for a long window:
   ```python
   await qmp.send("screendump", {"filename": str(path), "format": "ppm"})
   # ...sleep 10s...
   # diff with PIL: ImageChops.difference(a,b).getbbox() is None => identical
   ```
   Identical over 10s = suspicious, not conclusive (idle desktops are static).

3. **CPU trend (the strongest idle-vs-hung signal).** Sample QEMU cumulative CPU
   over several samples; a spinning/hung guest climbs steadily, an idle guest is
   flat/low:
   ```powershell
   powershell -NoProfile -Command "(Get-Process -Id <qemu_pid>).CPU"
   ```
   Take 3-5 samples ~2s apart. Climbing steadily (e.g. +2-3 CPU-sec per 2s) with
   a static screen = spinning/hung guest. Flat or low = possibly idle.

4. **Kernel-level input liveness (the decisive test).** Send a VT switch and
   pixel-diff. On any live Linux the VT switch MUST change the display:
   ```python
   await qmp.send("human-monitor-command", {"command-line": "sendkey alt-f2"})
   await asyncio.sleep(4)
   # screendump + diff vs before
   ```
   Also try a printable key and a pointer move. If NONE change the screen while
   run-state is `running` and CPU climbs, the guest is not processing input.

5. **Rule out a missing keyboard device (the input/device fork).** The launch
   may have pointer (`usb-tablet`) but no explicit keyboard; a default PS/2
   keyboard exists unless `-nodefaults`, but confirm. Relaunch with an explicit
   keyboard (`-device usb-kbd`, keep `usb-tablet`) and retest step 4. If input
   STILL fails with an explicit keyboard, it is NOT a device-config issue —
   proceed as a hung guest. (Pointer and keyboard are separate devices; a pointer
   move that doesn't show may also be a screendump not capturing a hardware
   cursor, so rely on the VT-switch test for liveness.)

6. **Guest network liveness (supporting signal only).** Check the forwarded SSH
   port banner:
   ```bash
   timeout 5 bash -c 'exec 3<>/dev/tcp/127.0.0.1/2224; head -c 60 <&3'
   ```
   A banner => guest network/kernel alive (desktop/input may still be stuck).
   Closed/refused => fully frozen OR no sshd — do not conclude frozen from this
   alone; combine with steps 3-5.

7. **Bridge/transport sanity (last).** Confirm the bridge owns the port, connected
   RFB+QMP, and auth_ok, and that a fresh client receives frames. If the guest
   passed steps 3-5 but the stream shows no new frames, re-check the bridge
   client (binary frames, see SKILL.md pitfall) and that it owns 8445.

## Interpretation table

| run-state | CPU | VT-switch changes screen? | Self-repaint | SSH banner | Conclusion |
|---|---|---|---|---|---|
| running | climbing steadily | NO | NO | closed | Hung/frozen guest after boot (guest-side) |
| running | flat/low | NO | NO | closed | Suspicious — check input device (step 5) and whether desktop is truly idle; a live desktop can be static but should still take a VT switch. If even VT-switch fails and CPU low, re-verify the QMP/HMP path and device. |
| running | any | YES | any | any | Guest alive and input works — a "0 frames" reading was a client/transport artifact (binary frames or stale bridge). |
| paused | ~0 | NO | NO | - | VM paused — resume/restart; not a bug. |
| running | climbing | YES (after device fix) | - | - | Was a missing keyboard device; now fixed. |

## Decision shortcut

- Input works on a clean explicit-keyboard boot? -> was device/config; fix and move on.
- Input fails, run-state running, CPU climbing, VT-switch no-change, reset leaves it
  black/failed? -> guest OS hung after boot (guest-side). The bridge faithfully
  streams the frozen frame and correctly produces no new frames after input; the
  problem is the guest, not the bridge. Without guest access (SSH/console) you
  cannot restart the desktop session — report honestly and request guest access
  or a known-good boot config.
- Re-test on every fresh boot: a guest that froze once may boot cleanly again;
  the fork test distinguishes a transient from a persistent hang.
