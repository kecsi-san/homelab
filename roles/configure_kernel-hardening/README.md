# configure_kernel-hardening

Sets a short list of kernel parameters and blocks four rarely used network protocol modules. It comes from a Lynis audit of the legacy EC2 host (KRNL-6000, NETW-3200), where the same settings were applied by hand on 2026-12-11.

## What it does

- Writes `/etc/sysctl.d/90-hardening.conf` from `kernel_hardening_sysctl` and loads that one file with `sysctl -p` when it changes (a bad value elsewhere in `/etc/sysctl.d` cannot block it).
- Writes `/etc/modprobe.d/blacklist-rare-net.conf` with `install <module> /bin/true` for each module in `kernel_hardening_blocked_modules`, so the module can never load. Nothing needs a reboot, and none of these modules is loaded on a web or mail host anyway.

## Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `kernel_hardening_enabled` | `false` | Playbooks run the role only when true |
| `kernel_hardening_sysctl` | `dev.tty.ldisc_autoload: 0`, `fs.protected_fifos: 2`, `net.core.bpf_jit_harden: 2` | Parameter to value |
| `kernel_hardening_blocked_modules` | `dccp`, `sctp`, `rds`, `tipc` | Modules that can never load |

## Settings left out on purpose

Lynis lists three more differences. They are not in the defaults, and the comments in `defaults/main.yml` say why:

- `kernel.modules_disabled = 1` blocks every module load until the next reboot. The edge node's GeoIP firewall uses a DKMS module that is rebuilt after each kernel update, so this would break it.
- `net.ipv4.conf.all.forwarding = 0` breaks Docker and any routing or NAT. Add it to the dict on hosts that have neither.
- `kernel.unprivileged_bpf_disabled`: Debian already sets 2, which is stricter than the 1 Lynis asks for.

Skip these three in the Lynis profile with `security_lynis_skip_tests` (see `setup_security-tools`) so the suggestion list stays short.

## Rollback

```bash
sudo rm /etc/sysctl.d/90-hardening.conf /etc/modprobe.d/blacklist-rare-net.conf
# the sysctl values return to the kernel defaults at the next reboot
```

## Usage

```yaml
- name: Configure kernel hardening
  ansible.builtin.import_role:
    name: configure_kernel-hardening
  become: true
  when: kernel_hardening_enabled | default(false)
  tags:
    - kernel-hardening
    - hardening
    - security
```
