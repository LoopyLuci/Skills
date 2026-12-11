# QEMU guest input: HMP vs QMP, device roles, and this build's quirks

Concrete command/naming reference for injecting keyboard/mouse into a QEMU guest.
Use HMP for key combos and QMP for single keys where the API allows; verify
against the actual QEMU build because parameter names differ.

## VT switch / key combos -> use HMP

```python
await qmp.send("human-monitor-command", {"command-line": "sendkey alt-f2"})
```
HMP `sendkey` sends a press+release atomically and accepts combo names like
`alt-f2`, `alt-f1`, `ctrl-alt-f2`. This is the reliable liveness test: a live
Linux guest MUST switch VT and change the display. Do not pass `hold_time`
(see below).

## Single keys / QMP send-key

QMP `send-key` takes a `keys` array of qcode entries, not a `data` string:
```python
await qmp.send("send-key", {"keys": [{"type": "qcode", "data": "a"}]})
```
Do NOT pass `hold_time` — this build rejects it:
`Parameter 'hold_time' is unexpected`.
Do NOT pass `data` with a value like `lctrl` — qcode names differ from HMP
names and that value is rejected (`Parameter 'data' does not accept value
'lctrl'`). For combos prefer HMP `sendkey`; for a single printable char QMP
`send-key` with a qcode is fine, but HMP `sendkey <char>` also works and is
simpler.

## qcode vs HMP name mismatch

QMP qcode names and HMP `sendkey` names are different namespaces. HMP accepts
`alt`, `f2`, `ctrl`, etc. as separate keys in `sendkey a b` style or as a combo
`alt-f2`; QMP `send-key` needs qcode entries (`alt`, `f2`, ...). A name valid in
one is not necessarily valid in the other. When a combo fails, check whether you
used the right transport for that name.

## Device roles

- `usb-tablet` -> absolute pointer (mouse), best for click/drag on the guest
  desktop. Pointer move may NOT appear in a `screendump` if the guest uses a
  hardware cursor — rely on the VT-switch test for liveness, not pointer pixels.
- `usb-kbd` -> USB keyboard. Add explicitly if the launch has none, to rule out
  a missing-keyboard fork.
- Default PS/2 keyboard exists on q35/x86 unless `-nodefaults` is passed. If
  you pass `-nodefaults`, you must add keyboard/pointer devices explicitly or
  guest input silently won't reach the guest (looks frozen).

## Input path in a streaming bridge

A bridge typically injects via the same QMP/HMP path you use directly, so if
direct QMP input works but bridge input does not, suspect the bridge client
(binary frames / stale process on 8445), not the guest input stack — but always
confirm guest liveness first (see guest-liveness-fork.md). The bridge must never
change run-state; verify run-state via QMP `query-status` directly.
