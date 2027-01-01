# configure_wireguard

WireGuard hub for a host with a public address, with an optional port relay into the tunnel. Used on
the EC2 edge node so that internet players reach the Minecraft server at home, which sits behind
carrier-grade NAT. Run it through `playbooks/ec2-wireguard.yml`.

## What it does

- Installs `wireguard` and generates the private key on the host. The key stays there.
- Writes `/etc/wireguard/wg0.conf` and enables `wg-quick@wg0`.
- For each entry in `wireguard_forwards`: DNAT from the public interface into the tunnel, source NAT
  so replies return the same way, and a matching FORWARD accept. Enables IPv4 forwarding.
- Keeps its rules in its own chains (`HOMELAB-WG-*`), so the host firewall and fail2ban are untouched.
- Drops everything else to or from the tunnel. Peers may ping the host but open no connections to it.

The server behind the tunnel sees every client as the hub's tunnel address, not the real source.

The security group or cloud firewall has to allow the listen port and the forwarded ports
(`terraform/aws/main.tf` for the edge).

## Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `wireguard_enabled` | `false` | Checked by the playbook |
| `wireguard_interface` | `wg0` | Interface name |
| `wireguard_address` | `10.99.0.1/24` | Hub address in the tunnel |
| `wireguard_listen_port` | `51820` | UDP port |
| `wireguard_public_interface` | default IPv4 interface | Where relayed traffic arrives |
| `wireguard_peers` | `[]` | `{name, public_key, allowed_ips}` |
| `wireguard_forwards` | `[]` | `{proto, port, to_address, to_port}`; `port` may be a range `a:b`, omit `to_port` to keep the port |

## Keys

The private key is not backed up. To replace it, delete `/etc/wireguard/wg0.key` and run the
playbook again: the role makes a new one, restarts the tunnel and gives the router the new public
key. A rebuilt host gets a new key the same way. Peers configured by hand would need the new public
key typed in.

## Check mode

The public key is not read and the service is not touched under `--check`.
