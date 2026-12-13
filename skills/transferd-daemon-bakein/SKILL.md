---
name: transferd-daemon-bakein
description: Build/run TransferDaemon and verify Continuum's gRPC panel.
---

# TransferDaemon bake-in for Continuum

## Build
- Source: git checkout `transferdaemon-318ae0ab59014800/6fbcc07` (rev `6fbcc077a830ec4a6d2dcd5409d74cfd4accc20d`); daemon crate `crates/transferd` (bin `transferd`), `crates/transferd-api` for clients.
- Windows toolchain: `C:\Users\Server\.cargo\bin\cargo.exe` (cargo 1.99.0). The Linux cargo in `/root/.cargo` builds Linux binaries and is not what Continuum uses.
- Example: `cargo.exe build -p transferd --bin transferd --target-dir <dir>` (debug ~3.5 min; release ~6 min). Windows cargo may see the checkout as `H:\CFS\cargo\git\checkouts/...`; a POSIX `/mnt/c/...` target dir passed to the Windows cargo lands under `H:\mnt\c/...`.
- Continuum depends on `transferd-api` as a git dep pinned to the same rev; rebuild the client after changing daemon sources.

## Run
- Default: gRPC on 127.0.0.1:50051 (tonic HTTP/2), peer listener 50052, control hub 127.0.0.1:50060.
- `TRANSFERD_ADDR` sets the gRPC addr (default `127.0.0.1:50051`); `TRANSFERD_DATA_DIR` sets the data base (default `%LOCALAPPDATA%`); `TRANSFERD_CONTROL=off` disables the control hub.
- On startup it generates a 64-hex token, writes `<data_dir>/transferdaemon/daemon_token`, prints the path, and restores the identity/contacts from the data dir.

## Client token supply
- `continuum-client/src/transferd.rs` uses `transferd_api::auth::resolve_token()`: `TRANSFERD_TOKEN` env, else the token file; validates 64 hex chars.
- Endpoint default `http://127.0.0.1:50051`; override `CONTINUUM_TRANSFERD_ENDPOINT` (loopback HTTP only, no TLS/remote hosts).
- No env var needed: share the default data dir and the client picks up the daemon's token file automatically.

## Verify
- Probe: small Rust bin depending on `transferd-api` (same rev) + `AuthChannel`; call `get_identity`, `get_contacts`, `get_messages`, `get_safety_number`, `get_transfers`, `send_text`, `send_file`. Expect identity/contacts/safety number and `Unauthenticated` for missing/wrong token.
- GUI: launch `continuum-client.exe --debug 9092`, click `Files & Messages` then `Connect to TransferDaemon`; the panel must show `Connected to the local TransferDaemon service.`, `Identity: <name>`, public key, contact, verified safety number, messages, and transfer rows.
- cua-driver SOM captures work, but synthetic PostMessage clicks/type do not reach egui text edits. Verify the send path with the probe API (same RPCs) and check the panel picked up queued sends.

## Constraints
- Per `docs/INTEGRATION_AUDIT.md`: Continuum streaming is native QUIC (ALPN `apq-2`) and must NOT be tunneled through Transferd. TransferDaemon is only for the file-transfer/messaging gRPC integration.
- Don't delete the daemon data dir casually: it holds identity/contacts; a restart regenerates the token and clients must reconnect.
