# Ansible Homelab Starter

A starter Ansible repository for managing a general-purpose Ubuntu VM (e.g., OCI Ampere A1 over Tailscale SSH) alongside an optional local workstation.

## Project Structure

```text
ansible-homelab-starter/
├── README.md
├── ansible.cfg
├── inventory.ini.example
├── site.yml
├── group_vars/
│   └── homelab.yml
├── host_vars/
│   └── homelab-vm.yml
└── playbooks/
    ├── base.yml
    ├── copilot.yml
    ├── docker.yml
    ├── go.yml
    ├── gh.yml
    ├── keyring.yml
    ├── node.yml
    └── rex.yml
```

## Prerequisites

1. **Ansible installed on your control node** (your laptop/desktop):
   ```bash
   # macOS
   brew install ansible

   # Ubuntu / Debian
   sudo apt update && sudo apt install -y ansible
   ```
2. **Reachability to your VM** over Tailscale SSH (or standard SSH key auth).
3. **Python 3** available on target Ubuntu hosts (included by default on Ubuntu images).
4. **Linux Copilot CLI targets:** Run `playbooks/node.yml` first to install Node.js 22+ and npm on Ubuntu 26.04+.

## Quick Start

1. Copy the example inventory and replace placeholders with your Tailscale IP or MagicDNS hostname:
   ```bash
   cp inventory.ini.example inventory.ini
   ```
2. Verify connectivity from your control node:
   ```bash
   ansible -i inventory.ini homelab -m ping
   ```
3. If the required collections are not installed, install them from the requirements file:
   ```bash
   ansible-galaxy collection install -r collections/requirements.yml
   ```
4. Run a **dry-run drift check** first (no changes made):
   ```bash
   ansible-playbook -i inventory.ini site.yml --check --diff
   ```
5. Apply the full playbook:
   ```bash
   ansible-playbook -i inventory.ini site.yml
   ```

## Common Commands

- **Run only one playbook:**
  ```bash
  ansible-playbook -i inventory.ini playbooks/docker.yml
  ansible-playbook -i inventory.ini playbooks/gh.yml
  ansible-playbook -i inventory.ini playbooks/go.yml
  ansible-playbook -i inventory.ini playbooks/go.yml -e go_latest_stable=true
  ansible-playbook -i inventory.ini playbooks/keyring.yml
  ansible-playbook -i inventory.ini playbooks/node.yml
  ansible-playbook -i inventory.ini playbooks/copilot.yml
  ansible-playbook -i inventory.ini playbooks/rex.yml
  ```
- **Target a single host:**
  ```bash
  ansible-playbook -i inventory.ini site.yml --limit homelab-vm
  ```
- **Preview which hosts a playbook will touch:**
  ```bash
  ansible-playbook -i inventory.ini site.yml --list-hosts
  ```

## Notes

- **Control node vs. target host:** Run Ansible from your laptop or a CI runner against the VM in `inventory.ini`. Only use `ansible_connection=local` if you intentionally want to manage the local machine itself.
- **Keep `inventory.ini` out of Git** if you add private IPs or host-specific secrets; commit `inventory.ini.example` instead.
- **Reboots:** `playbooks/base.yml` checks `/var/run/reboot-required` and reports it without force-rebooting the VM.
- **Docker group membership:** Adding a user to the `docker` group takes effect on the next SSH login session.
- **Copilot CLI:** `playbooks/copilot.yml` detects Linux or macOS; Linux uses npm and macOS uses the Homebrew cask. This playbook is opt-in and is not included in `site.yml`.
- **Go:** `playbooks/go.yml` installs a pinned, SHA-256-verified official Go archive on Linux by default. Pass `-e go_latest_stable=true` to use the latest stable release from Go's official metadata. macOS uses the `go` Homebrew formula. This playbook is opt-in and not included in `site.yml`.
- **GitHub CLI:** `playbooks/gh.yml` installs `gh` from GitHub's signed apt repository on Debian-based Linux and with Homebrew on macOS. Run `gh auth login` separately to authenticate.
- **Secret Service keyring:** `playbooks/keyring.yml` installs `libsecret-tools` and `gnome-keyring` on the homelab Linux hosts. It does not initialize or unlock a user keyring; on a headless host, `gh` may fall back to storing credentials in plaintext if no unlocked Secret Service is available.

