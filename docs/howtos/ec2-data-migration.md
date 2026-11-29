# EC2 edge: data migration runbook

Moves the data from the legacy mail and web host to the new edge instance. The edge pulls over the VPC with rsync, so nothing passes through the workstation. `ec2-rebuild-plan.md` (Phase 6) has the plan and the cutover order. This page has the commands, with the fixes learned in the tefl-com mail cutover.

Placeholders: `<old>` is the legacy host's private address, `<edge>` is the edge's private address, `<d1>` and `<d2>` are the two personal domains.

## Scope

| Data | Source on the legacy host | Target on the edge | Notes |
|------|---------------------------|--------------------|-------|
| DKIM private keys | `/var/lib/rspamd/dkim/*.mail.key` | same path | Selector `mail` only (the `*.default.key` files are unused). `_rspamd` has a different UID on each host, so copy with `--chown`. |
| Maildirs | `/home/<user>/Maildir/` for kecsi, orsi, peter, tamas | same path | `/home` is a symlink to `/srv/home` on the old host. Copy `Maildir/` only, never whole homes. |
| Other home data | `/home/kecsi` (everything but `Maildir/`, `.ssh`, dotfiles), `/home/nerymed`, `/home/linuxbox` | same path | The two accounts need entries in the Vault `ec2/users` secret first, with UIDs 1009 and 1010. |
| Websites | `/var/www/` (a symlink to `/opt/www`) | `/var/www/` | All sites, including the ones without an edge vhost yet. `www-data` is also in group `kecsi` on the old host, check which directories rely on it. |
| Vault data | `/opt/vault/data/` | same path | Last step, with Vault stopped on the old host. |
| `/srv` leftovers | `backups`, `munka`, `usr_src`, `usr_local`, `var_lib` | S3 or left behind | Reviewed. `backups` and `munka` were uploaded to S3 by hand. `usr_local`, `var_lib` and the other users' homes stay behind on purpose. Only `/usr/src/github.com` was copied from `usr_src`. |

## Deploy accounts (GitHub Actions)

`nerymed` and `linuxbox` are deploy accounts: GitHub Actions logs in with one ed25519 key each and pushes site updates. On the old host a `Match User` block gives them `AuthenticationMethods publickey`, so they skip Duo. The edge needs the same:

- Create both accounts (UIDs and GIDs 1009 and 1010, locked) through `ec2/users` in Vault, then `ec2-core.yml --tags users`.
- `duo_publickey_only_users` in `aws_edge.yml` lists them, and `configure_duo-ssh` renders the `Match User` blocks. Run `ec2-core.yml --tags duo` after the accounts exist.
- Their keys travel with the home copy (`/home/<user>/.ssh`). The accounts are new on the edge, so no existing `authorized_keys` gets overwritten.
- `nerymed` owns `/var/www/<site>/` for its site. `linuxbox` owns nothing under `/var/www` as far as the permissions show (the site directory belongs to `kecsi`, mode 755), so confirm which workflow uses it and what it writes before cutover.
- Check whether the workflows pin the server's SSH host key. The edge has different host keys from the old host, so a pinned key makes deploys fail with a host key mismatch after the Elastic IP swap, and so do everyone's `known_hosts` files. Either copy `/etc/ssh/ssh_host_*` from the old host to the edge at cutover, which keeps every client working, or update the pinned key in each workflow. Decide before the cutover.

## One-time setup

1. The migration key pair was created on the edge (`/root/.ssh/linuxbox-migrate`, no passphrase, never leaves the edge). The owner adds its public half to `~/.ssh/authorized_keys` of the SSH user on the old host, restricted to the edge's address:

   ```
   from="<edge>",no-agent-forwarding,no-port-forwarding,no-X11-forwarding ssh-ed25519 AAAA... edge-migration
   ```

2. Open one multiplexed connection from the edge, as root, inside `screen`. The old host asks for a Duo push on connect; every rsync below reuses this connection, so there is one push per session:

   ```bash
   sudo -i
   screen -S migrate
   ssh -fN -M -S /run/migrate.sock -i /root/.ssh/linuxbox-migrate -o IdentitiesOnly=yes \
     -o PreferredAuthentications=publickey,keyboard-interactive -o ControlPersist=60m \
     kecsi@<old>
   ```

3. Shorthand used below (run once in the same shell):

   ```bash
   SRC=kecsi@<old>
   RSH="ssh -S /run/migrate.sock -o IdentitiesOnly=yes"
   RSYNC="nice -n19 ionice -c3 rsync -aHAX --numeric-ids --stats --rsync-path='nice -n19 ionice -c3 sudo rsync' -e '$RSH'"
   ```

4. Before the first pass, add a swap file on the edge (1.9 GiB RAM, none configured). Postfix must not send mail from the edge until the DKIM keys below are in place; the MX still points at the old host, so nothing arrives there either.

Fail2ban is active on the old host. After one failed login, stop and look; do not retry in a loop. Add `-n` (dry run) to every rsync first and read the totals before the real pass. Add `--bwlimit=20000` if mail on the old host slows down.

## Pass 1: bulk copy (days before the cutover, hosts stay live)

DKIM keys (the edge generated its own keys on the first mail run; this replaces them with the live ones):

```bash
eval $RSYNC --include='*.mail.key' --exclude='*' --chown=_rspamd:_rspamd -n \
  $SRC:/var/lib/rspamd/dkim/ /var/lib/rspamd/dkim/
# drop -n for the real run, then:
systemctl restart rspamd
```

Check them against DNS without printing key material (the public key derived from each private key must equal the published `p=` value):

```bash
for d in $(ls /var/lib/rspamd/dkim/*.mail.key | sed -E 's#.*/(.*)\.mail\.key#\1#'); do
  dns=$(dig +short TXT mail._domainkey.$d | tr -d '" \n' | sed -E 's/.*p=//;s/;.*//')
  der=$(openssl rsa -in /var/lib/rspamd/dkim/$d.mail.key -pubout -outform DER 2>/dev/null | base64 -w0)
  [ "$der" = "$dns" ] && echo "$d OK" || echo "$d DIFFERS"
done
```

Maildirs. Only `Maildir/`: a whole-home copy once replaced `authorized_keys` on the new host and locked the admin out. `dovecot-uidlist` and `dovecot-uidvalidity*` are copied on purpose so IMAP clients keep their UIDs; the index files are rebuilt by Dovecot.

```bash
for u in kecsi orsi peter tamas; do
  echo "=== $u"
  eval $RSYNC -n --exclude='dovecot.index*' --exclude='dovecot.list.index*' \
    $SRC:/home/$u/Maildir/ /home/$u/Maildir/
done 2>&1 | tee /root/migrate-maildir-dry.log
```

Websites:

```bash
eval $RSYNC -n $SRC:/opt/www/ /var/www/
```

Other home data (after the `nerymed` and `linuxbox` accounts exist on the edge):

```bash
eval $RSYNC -n --exclude='/Maildir' --exclude='.ssh' --exclude='.bash*' --exclude='.profile' \
  --exclude='.gnupg' $SRC:/home/kecsi/ /home/kecsi/
eval $RSYNC -n $SRC:/home/nerymed/ /home/nerymed/
eval $RSYNC -n $SRC:/home/linuxbox/ /home/linuxbox/
```

Test one mailbox over IMAP on the edge (port 993) and check the folder names before moving on.

## Pass 2 and later: mirror passes

Plain rsync without `--delete` keeps files the old host has since renamed (a flag change renames a Maildir file) or deleted, so the edge ends up with duplicates and resurrected mail. From the second pass on, mirror, and protect the full-text index that lives inside `Maildir/`:

```bash
eval $RSYNC -n --delete-delay --exclude='xapian-indexes' \
  --exclude='dovecot.index*' --exclude='dovecot.list.index*' \
  $SRC:/home/$u/Maildir/ /home/$u/Maildir/
```

Read `Number of deleted files` in the dry run before the real pass. Files that exist only on the edge, such as test mail, get removed, which is what you want here.

## Freeze and cutover (short mail outage)

Order, taken from the tefl-com cutover:

1. On the old host: stop Postfix and Dovecot, and also `dovecot.socket` (Dovecot comes back through its socket unit otherwise). Stop and disable the socket too.
2. Final mirror pass for every Maildir, then a verification dry run: 0 deleted and 0 transferred for all users.
3. Stop Vault on the old host (`sudo systemctl stop vault`), then copy its data with the edge's Vault still stopped:

   ```bash
   systemctl stop vault
   eval $RSYNC --chown=vault:vault $SRC:/opt/vault/data/ /opt/vault/data/
   systemctl start vault
   ```

   Unseal with the original 2026-07-04 unseal keys (not in Ansible), then check `vault status` and the health endpoint.
4. Swap the Elastic IP with Terraform (`terraform apply` with the new instance id; show the plan first).
5. Re-run `ec2-web.yml` against the edge so the HTTP-01 certificates for the `.com` and `.net` domains issue, with the full `apache_vhosts`.
6. Test: first IMAP logins, an inbound message, an outbound message to a Gmail and a Microsoft address (SPF, DKIM and DMARC pass), Vault UI.
7. Keep the old instance for 24 hours, then snapshot the `/srv` volume and terminate it.

## Cleanup

- Delete `/root/.ssh/linuxbox-migrate*` on the edge and the matching line in `authorized_keys` on the old host.
- Close the multiplexed connection: `ssh -S /run/migrate.sock -O exit kecsi@<old>`.
- Turn `dkim_vault_sync` back on for the edge in `aws_edge.yml` if the Vault backup of the keys should follow the host again.
