# Store-driven cloud-init seed build (reinstall from the encrypted store)

Rule: a harness that must own reinstall drives it from its encrypted credential store — read root + user, hash, build, verify. Never a static password hash as the source, never a plaintext credential outside the store. The finished seed carries SHA-512 crypt hashes, not plaintext.

## Recipe

1. Read the user: `CredentialStore().get('vm-login/omarchy').value` is a JSON string `{"username","password","vm"}`. Add a root credential if absent: `cs.add('vm-login/omarchy-root','password',root_pw,...)` (VM-Harness holds the root; generate a strong one).
2. Hash both to SHA-512 crypt: `crypt.crypt(pw, crypt.mksalt(crypt.METHOD_SHA512))` (present in the Python 3.11 venv; deprecated but works) or `openssl passwd -6 -salt <salt> <pw>`.
3. Build the seed with `NoCloudSeed`/`build_seed`:
   - `username`, `password_hash=<user hash>` (goes into cloud-init `user-data` `passwd:`).
   - `extra_files={'user_configuration.json': <installer config, no password>, 'user_credentials.json': json.dumps({'root_enc_password': <root hash>, 'users':[{'username':user,'enc_password':<user hash>,'sudo':True,'groups':['wheel']}]})}`.
   - `contract=OMARCHY_CONTRACT`, `encrypt=False`.
4. `verify_seed(path, tuple(OMARCHY_CONTRACT.required))` → exit 0 only if it passes (`user_configuration.json` + `user_credentials.json` present).
5. Wire the reinstall to this builder. Note: `ops.py` `seed_build` takes `password_hash` as a caller argument (not store-sourced) — use this store-driven builder (or pass it the store-derived hash) so reinstall reads the store.

## Pitfalls

- The seed carries hashes, not plaintext — the plaintext lives only in the encrypted store; don't write it to a file or log.
- `user_configuration.json` is installer config (no password) — it stays a static file; the credentials come from the store via `user_credentials.json`.
- Build + verify before attaching to a fresh disk; a malformed seed silently falls back to an interactive wizard.