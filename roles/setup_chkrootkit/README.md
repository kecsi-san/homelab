# setup_chkrootkit

Installs `chkrootkit`, sets the options of its daily job and optionally creates the baseline it compares against.

## What it does

- Installs `chkrootkit`. The package ships `chkrootkit.timer`, which this role enables.
- Sets `RUN_DAILY`, `RUN_DAILY_OPTS`, `DIFF_MODE` and `MAILTO` in `/etc/chkrootkit/chkrootkit.conf` and leaves the rest of the file alone.
- Writes `/etc/chkrootkit/chkrootkit.ignore` from `chkrootkit_ignore_patterns`, when the list is not empty.
- With `chkrootkit_seed_baseline: true` and no `/var/log/chkrootkit/log.expected` yet, runs one scan and copies `log.today` to `log.expected`.

## How the daily job works

With `DIFF_MODE=true` the job mails a diff between `log.expected` (the baseline) and `log.today` (the latest filtered scan). Without a baseline it mails the whole output and tells you to create one. The baseline is a file, not a package setting, so nothing keeps it current: after a package upgrade changes the list of flagged files (a new Java or Node version, for example) the next run mails a diff until someone re-baselines.

`/etc/cron.daily/chkrootkit` exits when systemd is running, so running it by hand does nothing. To rescan, start the service:

```bash
sudo systemctl start chkrootkit.service
```

## Re-baselining after a reviewed change

```bash
sudo diff -u /var/log/chkrootkit/log.expected /var/log/chkrootkit/log.today   # read it first
sudo cp -a -f /var/log/chkrootkit/log.today /var/log/chkrootkit/log.expected
```

If the scan is stale (you fixed something since), run `sudo systemctl start chkrootkit.service` before the copy.

## Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `chkrootkit_enabled` | `false` | Playbooks run the role only when true |
| `chkrootkit_apt_packages` | `[chkrootkit]` | Packages |
| `chkrootkit_run_daily` | `true` | `RUN_DAILY` |
| `chkrootkit_run_daily_opts` | `""` | `RUN_DAILY_OPTS`; keep empty with diff mode on |
| `chkrootkit_diff_mode` | `true` | `DIFF_MODE`, mail a diff against the baseline |
| `chkrootkit_mailto` | `root` | `MAILTO`; empty prints to the journal |
| `chkrootkit_ignore_patterns` | `[]` | Extended regexps for `chkrootkit.ignore`; empty leaves the file alone |
| `chkrootkit_seed_baseline` | `false` | Create the baseline from the first scan when none exists |

## Notes

- The baseline accepts whatever the first scan finds, which is why seeding is off by default. Read the first scan's output on a host you trust before turning it on.
- Known false positives on a mail server with this setup: Postfix `smtps` on port 465 (bindshell check), the `dhclient` packet socket (`ifpromisc`), and `chklastlog` complaining about service accounts such as `vault` that never log in. The baseline absorbs them; the default `FILTER` already normalises the packet-socket line.
- The ignore file hides matching text from every run. Anchor each pattern, and use the baseline for output that is stable.

## Usage

```yaml
- name: Setup chkrootkit
  ansible.builtin.import_role:
    name: setup_chkrootkit
  become: true
  when: chkrootkit_enabled | default(false)
```
