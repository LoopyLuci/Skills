# Handshake log glossary + verification-signal matrix

Reference depth for reading a streaming server's handshake log and knowing which
observation proves what. Load this when the SKILL.md procedure's step 3/4/5 needs
finer detail than the quick table.

## Log-line glossary (QUIC/PAKE-style; stages in order)

- `Configuration loaded addr=... pairing_code=...` — server's real listen address
  and secret. Capture these; the client must match them.
- `TLS certificate loaded fingerprint=...` — cert ready; a later client TLS error
  here usually means cert/pin mismatch, not the transport.
- `QUIC endpoint bound successfully addr=...` — the UDP/QUIC socket is up. If this
  is absent and instead `EADDRINUSE`/`Only one usage of each socket address`, a
  duplicate/stale instance holds the port (clean slate, restart one).
- `Server started addr=...` — fully listening. Still not proof of a live stream.
- `New connection addr=<client-ip>:<port>` — transport reachable from that client.
  No line here = the client never reached the server (host/IP/port/firewall/network).
- `Client paired via PAKE ... client=<id>` — authentication SUCCEEDED; this is the
  line that proves the pairing, not the mere connect.
- `E2E encryption active for this session` — end-to-end keys negotiated.
- `Recording/streaming started ... session=<id>` — capture/session began.
- `frame-counter ... frames=N` — server captured/sent N frames. Climbing N = live
  stream. Flat N after pairing = pairing OK but stream not forwarded.
- `Anomaly detected: frame_size=... / encode_time=...` — perf warnings, not
  failures; note extreme spikes but don't treat as connection errors.
- `PAKE pairing failed ... wrong password` / `failed to decrypt public key` —
  secret/code mismatch (client field empty or != server `--pairing-code`).
- `Connection closed addr=...` right after a failed pair — expected on auth failure.

## Verification-signal matrix (what each observation proves)

| Observation | Proves | Does NOT prove |
|---|---|---|
| `New connection` line | transport reachability | any auth/streaming |
| `paired via PAKE` line | pairing/auth success | frames flowing |
| `E2E encryption active` | keys negotiated | frames flowing |
| `streaming started` / `session=` | capture session began | frames actually delivered to client |
| server `frames=N` climbing | server capturing+sending (live stream) | input liveness; client rendering |
| client state `Connected` | client believes it's connected | frames moving (can be true with none) |
| UI-hierarchy `Image` node (not "Waiting for frames…") | a frame rendered on client | input liveness |
| SAS/session code shown | E2E session live for host verification | input liveness |
| pixel-diff after input | input liveness (guest/desktop reacts) | — (this is the input proof, see qemu-vm-streaming) |

Rule of thumb: frame counter + Image node + Connected together prove a live
stream; only pixel-diff proves input. A single signal (especially the Connected
label) is not enough.
