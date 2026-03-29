# SSH Hardening Lite

Basic SSH hardening for Linux server (VPS, homelab, small setups).

This script applies a minimal security baseline to reduce common attack vectors.

---

## What it does

- Disables root login
- Disables password authentication
- Enforces key-based login
- Sets safer SSH defaults

---

## What it does NOT do

This is a minimal version.

It does not include:

- firewall setup
- fail2ban
- system-wide hardening
- autit logging
- docker security

---

## Quick Start

```bash
chmod +x harden-ssh.sh
sudo ./harden-ssh.sh
```

---

## Important

Keep an active SSH session open
Test access before closing you session

---

## Rollback
```bash
chmod +x rollback-ssh.sh
sudo ./rollback.sh
```

---

## Example Changes

See:
- examples/sshd_config.before
- examples/sshd_config.after

---

## Who is this for?

- VPS users
- Homelab setups
- Linux beginners who want a safer default

---

## Need more?

This is only a basic version.

The full setup includes:
- firewall baseline
- fail2ban configuration
- sysctl hardening
- audit logging
- docker host security

→ Full version available separately (coming soon)

---

## Disclaimer

Use at your own risk.
Always test changes before applying in production systems.
