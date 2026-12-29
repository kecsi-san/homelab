# setup_monitoring-tools

Installs local diagnostic tools on Debian hosts and turns on `sysstat` history collection, which
Debian leaves off after installing the package. With it on, `sar` can show what CPU, memory, disk
and network looked like earlier, for example during a stall.

The role does not send alerts or export metrics.

## Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `monitoring_tools_enabled` | `false` | Playbooks run the role only when true |
| `monitoring_tools_packages` | `sysstat`, `nvme-cli` | APT packages to install |

The `sysstat` settings are applied only when `sysstat` is in the list. Removing a package from the
list does not uninstall it.

## Usage

```bash
ansible-playbook -i inventory/aws_hosts playbooks/ec2-core.yml -e ec2_target=aws_edge -t monitoring
```
