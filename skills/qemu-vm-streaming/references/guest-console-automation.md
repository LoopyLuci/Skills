# Driving a headless guest console (QEMU TCP serial)

Procedure to log into and control a booted guest when you can't or won't use
the GUI — add a UEFI boot entry, start/enable services, run commands, verify
network. The console is the escape hatch when SSH/VNC is unavailable.

## Connect

- Launch QEMU with a bidirectional serial console on TCP:
  `-serial tcp:127.0.0.1:<port>,server=on,wait=on`
- `wait=on` is mandatory. With `wait=off` the guest boots before you attach and
  all early output (including the login prompt you need) is discarded — you
  connect to a shell that already passed login. Always attach in the first
  seconds, or re-boot.
- Windows has no AF_UNIX — do not try a unix socket for serial; use TCP.
- Drive with a Python socket. Send commands terminated with `\r` (not `\n`);
  read with a timeout loop until a known marker appears.

## Log in

- Wait for the login marker (`login:`), send the username, send the password
  (wait for `Password:` or a short delay), then wait for a shell.
- Do NOT detect the prompt by its literal string (`$`/`#`). Some shells (fish,
  pwsh) use a prompt like `~/ ` containing neither, so a prompt-string check
  falsely reports "login failed". Detect success by running a known command and
  reading its output (e.g. `echo READY_<token>`, or the cwd `/home/<user>`).

## Run commands / start services

- Prefer `sudo -S` with the password on stdin to act as root:
  `echo '<pw>' | sudo -S <cmd>`. Running `systemctl enable/start` as the
  non-root user triggers a polkit prompt (`Authentication is required to
  manage system service or unit files... Password:`) that HANGS the command —
  the service never starts. sudo as root skips polkit.
- Verify before concluding: `ss -tlnp | grep ':22 '` and
  `systemctl is-active <unit>`.

## Add a UEFI boot entry from the Shell

If the disk drops to `EFI Shell` instead of the OS (no Boot#### entry in NVRAM):

1. `fs0:` then list the bootloader: `dir \EFI` (look for systemd-bootx64.efi,
   BOOTX64.EFI, limine, etc.).
2. `bcfg boot add -b 0 fs0:\EFI\<loader>.efi "Name"`
3. `bcfg boot -o 0`
4. `reset`

Root cause of the Shell: the launcher booted a fresh writable vars template with
no boot entry. Point the writable vars at the store the installer wrote the
Boot#### entry into instead (see SKILL.md pitfall).

## Pitfalls

- `wait=off` loses early output — always `wait=on` or you connect too late.
- unix sockets don't exist on Windows — use TCP serial.
- `\n` instead of `\r` — commands may not submit.
- polkit prompt hangs `systemctl enable/start` when not via sudo — use `sudo -S`.
- prompt-string detection fails on fish/pwsh — use a known command's output.
- stale QEMU / hostfwd port owner: clean by port owner before a clean test
  (see the SKILL.md clean-slate rule).

## SSH to the guest (hostfwd :2222) and recovery

- The stock launcher writes the serial to a **file** (logging only, no input), so you cannot log in over it. To get an interactive console, relaunch QEMU with `-serial tcp:127.0.0.1:<port>,server=on,wait=on` (TCP, not unix — Windows has no AF_UNIX). `wait=on` is mandatory or you attach after the login prompt passed. You lose the file log; capture output from the TCP socket instead.
- SSH `:2222` returning no banner after a clean boot is usually the GUEST, not the bridge: sshd not running/listening, or firewalld blocking 22. Fix via the serial console: `sudo -S systemctl enable --now sshd`, `sudo -S systemctl disable --now firewalld` (or `firewall-cmd --permanent --add-service=ssh` + reload), persist (`systemctl enable sshd`), and verify `ss -tlnp | grep ':22 '` shows `0.0.0.0:22` and `systemctl is-active sshd`. A fresh QEMU launch re-establishes the hostfwd and clears a stale/hung forward on the previous instance — re-test after a clean launch before blaming sshd.
- When a Python/Paramiko SSH check to the hostfwd raises `SSHException: No existing session` / `WinError 10038` banner error, the verifier called `auth_password` before the client banner — call `transport.start_client()` (or pre-read the banner) before auth. The VM may be healthy; that is a verifier-ordering bug, not a guest failure.
