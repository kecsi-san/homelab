# setup_auditd

Installs `auditd` and loads a small rule set. Lynis (ACCT-9628) flags an auditd that runs with no rules, since it then records nothing useful.

## What it does

- Installs `auditd`.
- Writes `/etc/audit/rules.d/90-hardening.rules` from `auditd_rules` and loads the merged rules with `augenrules --load`.
- Enables and starts the service.

The default rules watch the places that matter on a web and mail host: account files, sudo, the sshd configuration and kernel module loading. Read the events with `sudo ausearch -k identity` (or `sudo aureport`).

The rules are not made immutable (no `-e 2`), because that would need a reboot to change them.

## Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `auditd_enabled` | `false` | Playbooks run the role only when true |
| `auditd_apt_packages` | `[auditd]` | Packages |
| `auditd_rules` | account, sudo, sshd and module-load rules | One audit rule per line |

## Notes

- Audit logs grow under `/var/log/audit`. The package rotates them, but a busy rule such as a syscall watch on `execve` can fill a small disk quickly, so add rules like that with care.
- `augenrules --load` keeps the old rules and reports an error if a line does not parse.

## Rollback

```bash
sudo rm /etc/audit/rules.d/90-hardening.rules
sudo augenrules --load
```

## Usage

```yaml
- name: Setup auditd
  ansible.builtin.import_role:
    name: setup_auditd
  become: true
  when: auditd_enabled | default(false)
  tags:
    - auditd
    - hardening
    - security
```
