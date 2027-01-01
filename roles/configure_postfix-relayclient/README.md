# configure_postfix-relayclient

Installs Postfix and sends all of a host's outgoing mail through one relay server, by default with a login on
the submission port, for networks that block outbound port 25. It edits only the relay settings with `postconf -e`,
so an existing hand-written `main.cf` keeps everything else.

It also clears Postfix's compatibility warnings: it sets `compatibility_level` and replaces
`smtpd_use_tls = yes` with `smtpd_tls_security_level = may`. These tasks need no credentials
and run alone with `-t postfix-compat`.

On a host without Postfix it preseeds an "Internet Site" install. It sets the mail name and,
optionally, root's alias. Other `main.cf` settings stay as they are.

## Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `postfix_relayclient_enabled` | `false` | Turns the role on |
| `postfix_relayclient_myhostname` | empty | `myhostname` and `/etc/mailname`, under a public domain |
| `postfix_relayclient_root_alias` | empty | Address for root's mail; empty leaves `/etc/aliases` alone |
| `postfix_relayclient_host` | empty | Relay host name; its certificate is verified |
| `postfix_relayclient_port` | `587` | Submission port |
| `postfix_relayclient_auth` | `true` | `false` for a relay that trusts the host by address; removes the password file |
| `postfix_relayclient_tls_level` | `verify` | `smtp_tls_security_level` towards the relay |
| `postfix_relayclient_inet_interfaces` | empty | `inet_interfaces`; `loopback-only` for a host that only sends |
| `postfix_relayclient_purge_exim` | `false` | Purge Exim's packages after Postfix replaces it |
| `postfix_relayclient_username` | empty | Account on the relay |
| `postfix_relayclient_password` | empty | Its password, from Vault |
| `postfix_relayclient_compatibility_level` | `3.6` | Postfix compatibility level |
| `postfix_relayclient_local_names` | `[localhost]` | Names delivered locally besides `$myhostname` |

On the server side, `setup_email-server` creates the account from `mail_smtp_accounts`.
