# hardened-iac

Terraform + Ansible provision and harden a multi-node Minecraft/web server on Azure with key-only SSH, Fail2ban, firewalling, non-root containers, a Cowrie honeypot and automatic instance repair.

**Status:** specification. See [`specs/001-hardened-iac/`](specs/001-hardened-iac/).

## Local setup

```
make setup      # enable the gitleaks pre-commit hook
make gitleaks   # full-history secret scan (docker)
```
