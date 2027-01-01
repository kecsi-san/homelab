---
title: "Ansible Roles Reference"
type: reference
status: stable
scope: [ansible]
created: 2026-03-30
updated: 2026-08-08
tags: [ansible, roles, reference]
---

# Roles

For current playbook wiring and a terser per-role summary, see `CLAUDE.md`'s "Roles Reference" section at the repo root. The two are maintained separately and can drift, so cross-check both when auditing.

Status legend: ✅ Done | 🔧 Implemented (not wired) | 🚧 Incomplete | 📋 Planned

---

## Naming Standard

Role names follow the pattern: **`<verb>_<subject>`** or **`<verb>_<subject>-<qualifier>`**

### Verbs

| Verb | When to use |
|------|-------------|
| `configure_` | Modifying config files, adjusting settings, or wiring shell initialisation |
| `setup_` | Installing packages/services or performing multi-step environment setup |
| `install_` | Installing a single tool or package manager via a package manager |
| `upload_` | Copying or deploying static files to remote hosts |
| `disable_` | Disabling or masking a system feature or service |
| `debian_` | OS-specific upgrade or migration tasks (Debian only) |
| `upgrade_` | Upgrading packages managed by a specific package manager (brew, uv, etc.) |
| `report_` | Notifications or announcements triggered at playbook completion |

### Subject

- Use **lowercase** only
- Use a **hyphen** (`-`) to separate multiple words within the subject: e.g. `setup_network-tools`, `setup_cloud-aws`
- Use an **underscore** (`_`) only as the separator between verb and subject

### Examples

```
configure_ssh          ✅ correct
setup_cloud-aws        ✅ correct
install_linuxbrew      ✅ correct
upload_fav_bgimages    ✅ correct
setupNetworkTools      ❌ wrong — no camelCase
setup_network_tools    ❌ wrong — underscores in subject
networktools_setup     ❌ wrong — subject before verb
```

---

## Directory and File Structure

Every role must have `tasks/main.yml` and `README.md`. Add the others as needed.

```
roles/<role-name>/
├── tasks/
│   └── main.yml           # Required — task definitions
├── defaults/
│   └── main.yml           # User-overridable variables (lowest precedence)
├── vars/
│   ├── main.yml           # Role-internal constants (not meant to be overridden)
│   └── os/
│       └── Debian.yml     # OS-specific variable overrides
├── files/                 # Static files deployed with ansible.builtin.copy
├── templates/             # Jinja2 templates deployed with ansible.builtin.template
├── handlers/
│   └── main.yml           # Handlers triggered by notify:
└── README.md              # Required — purpose, variables, usage, notes
```

Use `roles/role_template/` as a starting point when creating a new role.

---

## ✅ Done: implemented and wired into a playbook

| Role | Purpose | Playbook(s) |
|------|---------|-------------|
| `configure_etc-hosts` | Manages `/etc/hosts` with cluster node entries | k8s-nodes.yml |
| `setup_restic-backup` | restic backups of chosen directories to a shared repository via a systemd timer (gated by `restic_backup_enabled`) | none in this repo |
| `setup_piler-docker` | Piler email archive as a Docker Compose stack (Piler, MariaDB, Manticore, memcached) with pinned images, data on its own volume, loopback ports and secrets from variables (gated by `piler_docker_enabled`) | none in this repo |
| `configure_hostname` | Host name, FQDN and a managed `/etc/hosts` block, cloud-init `preserve_hostname`, optional `/etc/mailname` (gated by `hostname_enabled`) | ec2-core.yml |
| `configure_fzf` | Adds fzf shell integration to `~/.bashrc` | k8s-nodes.yml, fileservers.yml |
| `configure_git` | Deploys `~/.gitconfig`; SSH-format commit signing (reuses `configure_ssh-client`'s key), disabled on remote k8s-nodes.yml/fileservers.yml runs | k8s-nodes.yml, fileservers.yml, local-core.yml, personalise.yml |
| `configure_ssh-client` | Templates `~/.ssh/config` from Vault (`workstation/` mount); fetches only the keys a machine's config actually references | local-core.yml |
| `configure_bash-aliases` | Templates `~/.bash_aliases` (`eza`-based ls family, `alert`, `kx`/`kn`, maintenance aliases, `ecr-login`, `git-reset-author`; the last two only on workstations) | local-core.yml, k8s-nodes.yml, fileservers.yml |
| `configure_wsl2` | Templates full `/etc/wsl.conf`; WSL2-only, no-op elsewhere | local-core.yml |
| `configure_mc-theme` | Downloads the gruvbox256 Midnight Commander skin | personalise.yml |
| `configure_mdadm-monitor` | Sets `MAILADDR` for software RAID and keeps `mdmonitor` running; fails if a leftover `/etc/mdadm.conf` overrides the Debian file; gated by `mdadm_monitor_enabled` (default false) | fileservers.yml |
| `configure_oh-my-posh` | Installs Pluto OMP theme and shell init | k8s-nodes.yml, fileservers.yml |
| `configure_ssh` | Deploys SSH authorized key | k8s-nodes.yml, fileservers.yml, prerequisite.yml |
| `configure_sudo` | Configures passwordless sudo for `admin_user` | k8s-nodes.yml, fileservers.yml, local-security.yml, prerequisite.yml |
| `configure_mikrotik-router` | Upserts static DNS records and NAT (dst-nat) rules on MikroTik router via `community.routeros` API; manages API VIP, k3s wildcard, NFS alias, and port forwards | configure-router.yml |
| `configure_wireguard` | WireGuard hub with an optional UDP/TCP port relay into the tunnel (own iptables chains, everything else from the tunnel dropped); private key generated on the host; gated by `wireguard_enabled` (default false); used by `ec2-wireguard.yml` |
| `configure_mikrotik-wireguard` | Makes the MikroTik a WireGuard peer that dials out to the hub (works behind CGNAT) and limits the hub to the listed LAN services; the router generates its own key; used by `ec2-wireguard.yml` |
| `configure_cloudflare-zone` | Manages Cloudflare zone settings (ECH) and DNS A records via REST API; `proxied: false` for UDP services | configure-cloudflare.yml |
| `configure_k8s-auto-uncordon` | systemd timer + oneshot service on `kube_control_plane` nodes; waits per-node for `Ready` then uncordons; companion to `shutdown-k8s.yml`'s cordon step | post-k8s.yml |
| `configure_k8s-image-prune` | systemd timer + oneshot service on all kube nodes; runs `crictl rmi --prune` 45 minutes after boot and weekly while up (skipped if pruned in the last 6 days); removes only images no container uses | post-k8s.yml |
| `debian_upgrade` | `apt update && upgrade && autoremove` | k8s-nodes.yml, fileservers.yml, upgrade.yml, upgrade-local.yml |
| `disable_hibernation` | Disables suspend/hibernate via systemd | k8s-nodes.yml |
| `install_linuxbrew` | Installs Homebrew via `markosamuli.linuxbrew` galaxy role (Linux only) | local-core.yml |
| `install_nerd_fonts` | Installs Meslo LG + Fira Code Nerd Fonts via Homebrew | k8s-nodes.yml |
| `setup_legal_banner` | Deploys SSH/login banner; clears MOTD | k8s-nodes.yml, fileservers.yml |
| `setup_etckeeper` | Git-backs `/etc` via etckeeper | pre-k8s.yml, fileservers.yml |
| `setup_apt_repos` | Adds Docker CE apt repo; installs docker-ce + compose plugin; adds user to docker group | local-core.yml |
| `setup_iac-extra` | Installs opentofu, terragrunt, terrascan, tfupdate via Homebrew | local-cloud.yml |
| `setup_iac-terraform` | Installs terraform, terraform-docs, tflint via Homebrew; trivy is a role default but omitted in local-cloud.yml (handled by `setup_security-tools`) | local-cloud.yml |
| `setup_cloud-aws` | awscli, aws-sam-cli, session-manager-plugin; optional: okta-aws-cli, eksctl, aws-vault | local-cloud.yml |
| `setup_cloud-azure` | azure-cli; optional: azd, bicep, azcopy, kubelogin | local-cloud.yml |
| `setup_cloud-gcp` | google-cloud-sdk (gcloud/gsutil/bq); optional: gke-gcloud-auth-plugin, cloud-sql-proxy | local-cloud.yml |
| `setup_kube-extra` | Installs kubectl, helm, argocd, flux, kubeseal, krew via Homebrew; bash completions (Linux: `/etc/bash_completion.d/`; macOS: `bash-completion@2`); `k=kubectl` alias | local-kube.yml, post-k8s.yml |
| `setup_traefik` | Installs Traefik ingress controller via Helm (delegate_to: localhost); kubeconfig per cluster | post-k8s.yml |
| `setup_sealed-secrets` | Installs Sealed Secrets controller via Helm; cluster-specific key pair for git-safe encrypted secrets | post-k8s.yml |
| `setup_headlamp` | Installs Headlamp Kubernetes dashboard via Helm; ClusterIP service (Traefik routes via IngressRoute) | post-k8s.yml |
| `setup_argocd` | Installs ArgoCD via Helm (argo-helm chart); sets insecure mode for Traefik TLS termination; displays initial admin password | post-k3s.yml |
| `setup_argocd-apps` | Applies `kube-gitops/{k3s,k8s}/root.yaml` once via kubectl; ArgoCD self-manages all child apps after bootstrap | post-k3s.yml (post-k8s.yml after homelab rebuild) |
| `setup_longhorn` | Installs Longhorn distributed block storage via Helm | post-k8s.yml |
| `setup_minimal` | Installs base APT packages; optional Homebrew base packages | k8s-nodes.yml, fileservers.yml, local-core.yml |
| `setup_network-tools` | Installs network diagnostic tools (APT on Linux, Homebrew on macOS) | k8s-nodes.yml, fileservers.yml, local-core.yml |
| `setup_monitoring-tools` | Local diagnostic tools (sysstat with history collection, nvme-cli) | ec2-core.yml |
| `setup_security-tools` | fail2ban + rkhunter (APT), lynis (Cisofy repo), trivy (Homebrew); AIDE excluded on k8s-nodes.yml/fileservers.yml (too CPU/memory-heavy on dynamic/large storage); opt-in debsums check, config file modes, root-only compilers via `dpkg-statoverride` and a Lynis profile with deliberate skips | k8s-nodes.yml, fileservers.yml, local-security.yml |
| `setup_python-uv` | Installs uv CLI tools and Python library packages | local-core.yml |
| `setup_k3s` | Single-node k3s local dev cluster (Linux native / macOS via k3d) | k3s.yml |
| `setup_go-dev-tools` | go, gopls, golangci-lint via Homebrew; optional: delve, goreleaser, ko, air | local-dev.yml |
| `setup_nodejs-dev-tools` | node, pnpm via Homebrew (macOS/nvm) or NodeSource apt repo (`nodejs_install_method: apt-nodesource`, root-owned servers); optional brew + npm global packages | local-dev.yml, fileservers.yml |
| `setup_rust-dev-tools` | rustup + stable toolchain (rustc, cargo, rustfmt, clippy); optional cargo tools | local-dev.yml |
| `upgrade_brew` | `brew update && upgrade && cleanup`, formulae and casks, cross-platform (Linux/macOS brew paths via vars/os/) | upgrade.yml, upgrade-local.yml |
| `upgrade_python-uv` | `uv tool upgrade --all` + `uv pip install --upgrade` in devops venv | upgrade.yml, upgrade-local.yml |
| `upload_fav_bgimages` | Copies wallpapers to `/usr/share/backgrounds/`; generates GNOME XML descriptor (Linux only) | k8s-nodes.yml |
| `upload_profile_image` | Sets user profile picture: GNOME/GDM via AccountsService (Linux); macOS account picture via `dsimport`/`dscl`; source path set via `profile_image_src` | personalise.yml, k8s-nodes.yml |
| `setup_users` | Creates named EC2 system users with pinned UIDs (critical for data migration), SSH authorized keys, password hashes, group memberships; removes absent users while preserving home dirs | ec2-core.yml |
| `setup_email-server` | Full email stack: Postfix (multi-domain, PAM/system users, LMTP, postscreen, DNSBL, DANE), Dovecot (IMAPS, PAM auth, FTS Xapian), Rspamd (DKIM 2048-bit, SPF, greylisting), OpenDMARC | ec2-mail.yml |
| `setup_unbound` | Installs Unbound as a full recursive, DNSSEC-validating resolver, no forward-zone (required for Postfix DANE); disables systemd-resolved; writes static `/etc/resolv.conf` (unbound primary, AWS VPC resolver fallback) | ec2-core.yml |
| `setup_aws-ssm-agent` | Installs and enables the AWS SSM agent; out-of-band rescue path (AWS Console → Session Manager) independent of sshd | ec2-core.yml |
| `setup_geoip` | Keeps `xt_geoip` firewall data fresh (xtables-addons DKMS, geoipupdate, `/etc/GeoIP.conf` from Vault `ec2/maxmind-geoip`, `.mmdb` → `/usr/share/xt_geoip` builder chained after geoipupdate); no firewall rules | ec2-core.yml |
| `setup_firewall` | Host iptables firewall in its own chain: trusted sources, SSH allow-list, optional SSH country filter, static drops; boot-time unit, never flushes fail2ban/Docker chains | ec2-core.yml |
| `setup_fail2ban` | fail2ban with a generated drop-in (ignore list, ban times, jails), config-tested before restart | ec2-core.yml |
| `configure_kernel-hardening` | sysctl drop-in and blocked rare network protocol modules (`dccp`, `sctp`, `rds`, `tipc`), from a Lynis audit | ec2-core.yml |
| `setup_auditd` | auditd with a small rule set (accounts, sudo, sshd config, module loading) | ec2-core.yml |
| `setup_chkrootkit` | chkrootkit with its systemd timer, daily job options, optional ignore patterns and an opt-in baseline | ec2-core.yml |
| `configure_duo-ssh` | Migrates SSH MFA from `ForceCommand login_duo` to PAM-based `pam_duo.so`, scoped to sshd only via `/etc/pam.d/sshd` | ec2-core.yml |
| `configure_ssh-hardening` | Codifies sshd connection/session hardening (`MaxAuthTries`, `PermitRootLogin no`, etc.) as a drop-in | ec2-core.yml |
| `configure_postfix-smarthost` | Relays mail for selected recipient domains (the Microsoft consumer domains by default) through an authenticated smarthost, Amazon SES by default, and leaves all other mail on direct delivery; changes only the relay settings with `postconf -e`, keeps the host's own `transport_maps`, uses plain tasks instead of handlers; credentials from Vault `ec2/ses-relay`; gated by `postfix_smarthost_enabled` | ec2-smarthost.yml |
| `configure_postfix-relayclient` | Installs Postfix, sets the mail name and root alias, and sends all of a host's outgoing mail through an authenticated server on port 587 (for networks that block port 25); edits settings with `postconf -e` and leaves the rest of `main.cf`; no defaults for host and credentials; gated by `postfix_relayclient_enabled` (default false) | fileservers.yml |
| `setup_apache2` | Apache2 with ModSecurity, ModEvasive, certbot (HTTP-01 webroot + DNS-01 Route53); variable-driven vhosts for static sites, full proxies, and path-specific proxies; OCSP stapling; HSTS | ec2-web.yml |
| `setup_vault` | HashiCorp Vault from HashiCorp APT repo; file backend; `127.0.0.1:8200` listener (Apache-proxied); systemd unit; version pinning with apt-mark hold | ec2-vault.yml |
| `setup_nfs-backup` | Carves LV from existing VG, formats ext4, mounts at `/backups`, installs + configures nfs-kernel-server | backup-nfs.yml |
| `setup_restic-rest-server` | Downloads restic REST server binary, installs to `/usr/local/bin`, runs as systemd service on `:8000` storing repos in `/backups/restic-repos/`; `--no-auth` (LAN-only) | backup-nfs.yml |

---

## 🚧 Incomplete: needs work before use

| Role | Purpose | Notes |
|------|---------|-------|
| `setup_vscode` | Installs VS Code (apt on Linux, Homebrew Cask on macOS) and configures extensions | On WSL2 VS Code runs on Windows, not Linux, so the extension install step may not work as expected. Enabled is `false` by default in `local-dev.yml` until this is resolved. | 

---

## 📋 Planned: empty placeholders

| Role | Intended Purpose |
|------|-----------------|
| `setup_bichon` | Self-hosted email archive (Bichon, Rust, IMAP pull, React UI); see `docs/research/email-archive-software.md` |
| `setup_email-tools` | Email client tools |
| `setup_mlops-tools` | MLOps tooling (MLflow, DVC, ZenML, Prefect, etc.) |
| `setup_aiops-tools` | AIOps tooling (OpenTelemetry, Prometheus, Grafana CLI, etc.) |
| `setup_mle-tools` | ML Engineering tooling (BentoML, Feast, vLLM, etc.) |
