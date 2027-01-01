---
name: remote-streaming-verification
description: "Verify a streaming client is paired and frames flow live."
version: 1
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [streaming, pairing, pake, quic, e2e, android, verification, frame-counter]
    related_skills: [qemu-vm-streaming, screenbuddy-fleet-verification]
---

# Remote streaming: pair a client to a server and verify live streaming

Get a desktop/streaming server paired with and streaming to a client (Android app
in the reference case), and prove frames are actually flowing. The hard part is not
connecting — it is (a) matching the client config to the server's real endpoint and
secret and (b) proving the stream is live instead of trusting a "Connected" label.

## When to use

- Pairing a mobile/desktop client to a streaming server (QUIC/PAKE or any
  secret-handshake transport) and confirming the desktop is being streamed.
- The client reaches the transport but pairing/authentication fails ("wrong
  password", handshake abort) — decide config mismatch vs real bug.
- Any time you would otherwise report "it's connected" without proof frames flow.

## Order of work

### 1. Put the server in a clean single state
Stale server instances hold ports and serve old config. Clean slate per
[qemu-vm-streaming](qemu-vm-streaming)'s stale-process rule (kill by port owner,
then by name; verify ports free). Then start ONE server and confirm a CLEAN bind,
not just "process started": the log must show the TLS cert fingerprint loaded,
the QUIC endpoint bound on the listen address, and "Server started" — and NO
`EADDRINUSE` / "Only one usage of each socket address" (that error means a
duplicate/stale instance holds the port). Record the server's real pairing secret
(`--pairing-code ...`) and listen address — the client must be configured to
exactly these.

### 2. Match the client config to the server (the usual real cause of failure)
- **Host**: set the client's host:port to the actual reachable endpoint on the
  client's ACTIVE network interface — not a placeholder default. Identify which
  interface the client is on (a USB-tether/RNDIS interface typically gives a
  192.168.x.x; the host is the other address in that /24). A default like
  192.168.1.10:4433 is a placeholder and fails silently. Confirm client and host
  share a subnet with a direct route before blaming the app.
- **Pairing secret/code**: the client's pairing-code field must EXACTLY equal the
  server's `--pairing-code` (or secret) value. An empty or wrong field is the #1
  cause of a transport connect that succeeds then dies at PAKE.

### 3. Connect and confirm the full handshake
Tap/connect, then watch the server log for the progression, in order:
`New connection` → `paired via PAKE` (client identified) → `E2E encryption active`
→ `recording/streaming started`. If you stop at "New connection", the transport
is up but auth failed — use the diagnosis table below.

### 4. Verify streaming is LIVE with multiple signals (not one)
A "Connected" label can be true with no frames moving. Combine:
- **Server frame counter climbing** (`frames=N` incrementing, ~size per frame)
  proves the server is capturing and sending — this is the streaming proof.
- **Client state = Connected** (not merely "attempting").
- **Client UI hierarchy shows an Image node** (the desktop frame actually
  rendered, not a "Waiting for frames…" placeholder).
- **SAS/session code shown** in the client for host verification (completes the
  trust check on the host side).
Frame counters prove capture+send; they do NOT prove input liveness (input needs
pixel-diff — see qemu-vm-streaming). Complementary, not duplicative.

### 5. Diagnose a pairing/authentication failure
Read the SERVER log — it names the exact failure. Decision table:

| Server log says | Meaning | Do |
|---|---|---|
| `PAKE pairing failed ... wrong password` / `failed to decrypt public key` | secret/code mismatch | Re-check client pairing-code == server `--pairing-code`; also check the client didn't submit empty |
| transport connects, then closes with no pair line | secret/handshake rejected, or TLS/cert mismatch | Compare listen address + any TLS/cert pinning the client expects |
| no `New connection` at all from the client IP | client never reached the server (wrong host/IP/port, firewall, or different network) | Fix config/Host; verify client→host route |
| `New connection` + paired + E2E active but no frame counter | pairing OK but stream not started/forwarded | Check server encode/stream path and client frame-poll |

Do not assume a client bug when the server log names a config mismatch — check
both sides before changing code.

### Reconnect-loop triage — check the handshake before the media loop

A tight reconnect loop ("Connected" then "Reconnecting" every ~0.5s, dozens of
attempts per minute) is not automatically a media/frame bug. Triage in this order
and stop as soon as one answers it:

1. Did the frame counter ever climb? If it stayed flat from the very first
   connection onward, the stream never started — suspect the handshake, not the
   media path.
2. Read the server log per connection alongside the frame counter: if the counter
   never moved and every connection shows `New connection` → `PAKE pairing failed`
   → `Connection closed` within milliseconds, repeated each attempt, the handshake
   is rejecting every client — the loop is pairing, not media (see the table
   above for what each line means). Zero frames ever in a loop of dead handshakes
   is pairing, full stop; do not instrument the media loop.
3. Compare the two ACTUAL pairing codes: the server's real `--pairing-code` from
   its startup log (the running config, not what you intended to launch) against
   the client's ACTUAL code from its launch args/config (not its default). A
   server rebuilt or restarted with a different `--pairing-code` than the running
   client was launched with produces exactly this loop and looks like a frame bug.
4. Only once every connection reaches `paired via PAKE` → `E2E encryption active`
   and still dies or stalls with a flat frame counter do you instrument the media
   loop (server send failure / client stream-end) — and then log the exact break
   reason at each loop exit so every close is attributable.

The handshake check is cheap and decisive; media-loop instrumentation is expensive
and premature until the handshake is green and frames are demonstrably flowing.

## Always-on rules

- **Verification-first, measured not asserted.** Report what you measured (frame
  counter values, handshake progression, UI state/Image node), not that it
  "seems connected". No stubs, no plausible-looking output.
- **The server log is the ground truth for handshake/auth failures.** It names
  the exact stage and reason; read it before concluding the client is broken.
- **Config must match the server exactly** (host endpoint + pairing secret). A
  transport connect that dies at PAKE is almost always a config mismatch, not code.

For the log-line glossary and the full verification-signal matrix, see
[references/handshake-log-glossary.md](references/handshake-log-glossary.md).

## Pitfalls

- **An empty pairing-code field still "connects" at transport level** then fails
  PAKE with "wrong password" — the transport connects, auth fails. Don't read the
  transport connect as success; watch for the `paired via PAKE` line.
- **A placeholder default host in the client is not the real host.** Always set
  the actual reachable endpoint on the client's active interface and confirm the
  same-subnet route first.
- **Don't use the client "Connected" label alone as proof of streaming** — prove
  it with the server frame counter climbing + an Image node in the UI hierarchy.
- **Duplicate server instances cause silent config failures** (one holds the port,
  the new one exits on EADDRINUSE) — clean slate and confirm ONE clean bind.
- **A rebuild/restart can silently change the effective pairing code.** The client's
  default pairing code is not necessarily the code the running client was launched
  with — read the client's ACTUAL code from its launch args and the server's ACTUAL
  code from its startup log and confirm they match after every rebuild/restart. A
  server restarted with a different `--pairing-code` than the client was launched
  with yields a permanent reconnect loop that mimics a media/frame bug.
