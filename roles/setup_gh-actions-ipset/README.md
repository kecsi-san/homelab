# setup_gh-actions-ipset

Keeps two ipsets of GitHub-hosted runner addresses current, so SSH from GitHub Actions can be allowed through a country filter. Runner addresses rotate, and GitHub's guidance is to poll `api.github.com/meta` instead of pinning a list.

## What it does

- Installs `ipset`, `jq` and `curl`.
- Installs `/usr/local/sbin/refresh-gh-actions-ipset`: downloads the `actions` ranges, builds them into temporary sets and swaps them in, so the live sets are never empty. A failed download changes nothing.
- Saves the sets to `gh_actions_ipset_conf` after each refresh. `gh-actions-ipset-restore.service` loads that file at boot, before `homelab-firewall.service`, so a rule that refers to a set never loads against a missing one.
- Runs the refresh once during the play (the firewall's rule syntax check needs the sets to exist) and then daily through `gh-actions-ipset-refresh.timer`.

The role adds no firewall rule. The ACCEPT rule comes from `setup_firewall` through `firewall_ssh_ipsets_v4` and `firewall_ssh_ipsets_v6`, placed before the country filter.

## Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `gh_actions_ipset_enabled` | `false` | Playbooks run the role only when true |
| `gh_actions_ipset_v4` / `_v6` | `gh-actions` / `gh-actions6` | Set names |
| `gh_actions_ipset_ipv6` | `true` | Also fill the IPv6 set |
| `gh_actions_ipset_calendar` | `*-*-* 04:00:00` | systemd `OnCalendar` for the refresh |
| `gh_actions_ipset_random_delay` | `30m` | Random delay added to each run |
| `gh_actions_ipset_conf` | `/etc/homelab-firewall/gh-actions-ipsets.conf` | Saved sets for the boot restore |
| `gh_actions_ipset_meta_url` | `https://api.github.com/meta` | Source of the ranges |

## Example

```yaml
gh_actions_ipset_enabled: true
firewall_enabled: true
firewall_ssh_ipsets_v4: [gh-actions]
firewall_ssh_ipsets_v6: [gh-actions6]
firewall_ssh_countries: [HU, GB]
```

## Verify

```bash
sudo ipset list -t gh-actions            # header only: type and number of entries
sudo iptables -S HOMELAB-INPUT | grep match-set
systemctl list-timers gh-actions-ipset-refresh.timer
sudo journalctl -u gh-actions-ipset-refresh.service -n 5
```

An address is allowed when `sudo ipset test gh-actions <address>` succeeds.

## Notes

The ranges list covers every GitHub-hosted runner, not only your repositories, so anyone running a workflow on GitHub-hosted runners can reach the SSH port. What stops them is the key and the fail2ban jail. A self-hosted runner or a bastion with a fixed address is the stricter alternative.
