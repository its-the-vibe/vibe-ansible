## Secrets & Ansible Vault (macOS Keychain)

Encrypted variables (such as Grafana Cloud `remote_write` tokens) live in Ansible Vault files (e.g., `group_vars/vault.yml`) and are never committed in plaintext. On macOS, the Vault password is stored in the legacy Keychain via `security` and fetched at runtime by an executable script kept outside this repository—not in Apple's Passwords app, which lacks a clean non-interactive CLI bridge for automation.

### 1. Store the Vault password in macOS Keychain
```bash
security add-generic-password \
  -a "$USER" \
  -s "ansible-vault-homelab" \
  -w
```

### 2. Create the helper script outside the repo
```bash
mkdir -p ~/.config/ansible
cat <<'EOF' > ~/.config/ansible/vault-keychain.sh
#!/usr/bin/env bash
set -euo pipefail
security find-generic-password -a "${USER}" -s "ansible-vault-homelab" -w
EOF
chmod 700 ~/.config/ansible/vault-keychain.sh
```

### 3. Run playbooks with the Keychain script
```bash
# Per-run flag
ansible-playbook -i inventory.ini playbooks/alloy.yml \
  --vault-password-file ~/.config/ansible/vault-keychain.sh

# Or via environment variable
export ANSIBLE_VAULT_PASSWORD_FILE="$HOME/.config/ansible/vault-keychain.sh"
ansible-playbook -i inventory.ini playbooks/alloy.yml
```

### Notes
* **Keychain prompts & headless runs:** First access may prompt macOS Keychain approval; unattended SSH/daemon sessions without GUI Keychain unlock can fail.
* **Repo hygiene:** Keep `inventory.ini` (with private IPs/Tailscale targets) and secret files out of Git, committing `inventory.ini.example` and encrypted Vault files instead.
* **Rotation:** Update the `ansible-vault-homelab` Keychain entry whenever you rekey your Vault files.