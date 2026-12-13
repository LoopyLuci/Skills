# Provisioning / reinstalling from an encrypted credential store

When an app provisions or reinstalls a resource (VM, device) and holds the
credentials in its encrypted store, source them from the store by default instead
of taking a password argument. The app is the automatic owner; the agent must not
handle or ask for a secret.

## Pattern
1. Read the credential record from the store — JSON-shaped
   `{username, password, vm}` for the user, plus a separate root credential (often
   a plain password). Do not accept a `password` parameter for the store-sourced
   path.
2. Hash to the target scheme — Linux usually SHA-512 crypt (`$6$...`), via the
   platform `crypt` module or `openssl passwd -6`. Never put the plain password in
   the artifact; store only the hash.
3. Build the provisioning artifact (cloud-init NoCloud seed, etc.) from the store
   creds + the installer config, then verify it (required files present).
   Delegate to a proven builder rather than reimplementing the build.
4. If the credential is missing or not decryptable → raise a named error
   (`not_found` / `decryption failed`). Never fabricate a password or a success.

## Wiring an op
- The op signature should not require a password for the store-sourced path; when
  no password is supplied and a username/cred name is, resolve from the store.
- Keep a direct password path only for callers that genuinely have the secret out
  of band; default to the store.

## Testing
- Isolated encrypted store (tmp_path) + temp installer config → build + verify the
  artifact with no password argument (deterministic, hermetic).
- The REAL store: verify in a clean subprocess with a clean environment (do not
  inherit the test runner's `os.environ` — another test may have polluted it in
  process), because the disk/store can be intact while the in-process view is
  polluted. Skip only if the store is genuinely unavailable.

## Pitfalls
- Fabricating a default password or a "success" when the store lacks the credential.
- Reimplementing the artifact builder instead of delegating (drift + unverified).
- Reading the real store in-process in a suite where another test mutated the
  passphrase/env → false "decryption failed" → skip/fail. Use a clean subprocess.