# configure_mdadm-monitor

Sets the alert address for Linux software RAID and keeps `mdmonitor` running. It fails if an
old `/etc/mdadm.conf` overrides `/etc/mdadm/mdadm.conf`, instead of deleting it.

`mdadm` and a working mail setup must already be in place.

## Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `mdadm_monitor_enabled` | `false` | Turns the role on |
| `mdadm_monitor_mailaddr` | `root` | Alert recipient |

Send a test alert with `mdadm --monitor --scan --oneshot --test`.
