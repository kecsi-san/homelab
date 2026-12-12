# setup_security-tools

Installs security scanning and hardening utilities.

## What it does

### APT packages

| Package | Purpose |
|---------|---------|
| `fail2ban` | Brute-force protection; bans IPs after repeated auth failures |
| `rkhunter` | Rootkit scanner and system integrity checker |

### Cisofy apt repo

Adds the official [Cisofy](https://cisofy.com) apt repository and installs:

| Package | Purpose |
|---------|---------|
| `lynis` | Security auditing and hardening tool for Linux systems |

### Homebrew

| Package | Purpose |
|---------|---------|
| `trivy` | Vulnerability and misconfiguration scanner for containers, IaC, and filesystems |
| `hadolint` | Dockerfile linter; best-practice and security checks |

> `trivy` is also installed by `setup_iac-terraform`: the duplicate is intentional so this role is self-contained.

### Opt-in hardening (all off or empty by default)

These come from a Lynis audit of the legacy EC2 host. Each is switched on by a variable, so workstations and kube nodes that share the role are unaffected.

| Feature | Variable | What it does |
|---------|----------|--------------|
| debsums | `security_debsums_enabled` | Installs `debsums` and sets `CRON_CHECK` (default `daily`). The cron job prints something only when a package file differs from apt's checksum (PKGS-7370). |
| File modes | `security_file_modes` | List of `{path, mode}` applied with `file` on every run, so a package upgrade that resets a mode is corrected on the next run. Meant for `/etc/crontab`, `sshd_config` and the `cron.*` directories (FILE-7524). |
| Package-owned binaries | `security_statoverrides` | List of `{path, mode}` set with `dpkg-statoverride`, which dpkg re-applies on every upgrade. Use it to make the compilers root-only (HRDN-7222) without removing them. |
| Lynis profile | `security_lynis_skip_tests` | Writes `/etc/lynis/custom.prf` with `skip-test=` lines for deliberate decisions, so the suggestion list shows only what is still open. |

A compiler is needed wherever DKMS builds a module. The edge node's GeoIP firewall uses `xtables-addons-dkms`, which rebuilds on every kernel update as root, so the compilers there are restricted to root and not removed. Point `security_statoverrides` at the real file (`readlink -f /usr/bin/gcc`), not at a symlink; the path changes with the gcc version.

## Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `security_apt_packages` | `[aide, fail2ban, rkhunter]` | APT packages to install |
| `security_debsums_enabled` | `false` | Install debsums and set its cron check |
| `security_debsums_cron_check` | `daily` | Value of `CRON_CHECK` in `/etc/default/debsums` |
| `security_file_modes` | `[]` | `{path, mode}` entries, optionally `owner` and `group` |
| `security_statoverrides` | `[]` | `{path, mode}` entries for package-owned binaries, optionally `owner` and `group` |
| `security_lynis_skip_tests` | `[]` | Lynis test ids to skip, or `TEST-ID:detail` |

## Usage

```yaml
- name: Setup security tools
  ansible.builtin.import_role:
    name: setup_security-tools
  tags:
    - security
```

## Notes

- APT tasks and repo setup require `become: true` internally
- Homebrew tools (`security_brew_tools`, default `trivy` and `hadolint`) run as user (`become: false`); set the list to `[]` on hosts without Homebrew, as `ec2-core.yml` does for the EC2 edge node
- `lynis` can be run manually: `sudo lynis audit system`
- `rkhunter` initial database: `sudo rkhunter --update && sudo rkhunter --propupd`
- `aide` (file integrity monitoring) is supported but **not** in the default
  `security_apt_packages` and not used by any playbook; `dailyaidecheck.timer`'s
  daily full-filesystem hash cost 15+ min CPU and a ~20G memory peak per kube
  node. If a caller passes `aide` in `security_apt_packages`, the role deploys
  Kubernetes/NFS scan exclusions, suppresses its (undeliverable, no MTA) mail
  report, and initializes its baseline database. Whenever `aide` is **absent**
  from the list, the role actively tears down a previously-installed instance
  (stops/disables the timer, purges `aide`+`aide-common`, removes leftover
  config and the baseline database); so removing it from the list is enough
  to fully disable it on hosts that had it before.
