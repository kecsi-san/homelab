# configure_mikrotik-wireguard

Makes a MikroTik router a WireGuard peer that dials out to a hub, and limits what the hub may reach
on the LAN. Used by `playbooks/ec2-wireguard.yml`; the hub is role `configure_wireguard`.

## Tasks

- `main.yml`: creates the interface and tunnel address. The router generates its own private key;
  the public key is returned in `mikrotik_wireguard_public_key`.
- `peer.yml` (`tasks_from: peer`): adds the firewall rules, then the peer with a keepalive.

The firewall rules go at the top of the filter table: accept the services in
`mikrotik_wireguard_allow`, then drop every other new connection from the tunnel, both forwarded and
to the router itself. The hub is an internet-facing host, so it gets no general access to the LAN.

Rules and the interface are matched by name and comment. Removing the role's setup is manual.
Changing `mikrotik_wireguard_address` adds a second address instead of replacing the first.

## Variables

Router login comes from `mikrotik_host`, `mikrotik_user` and `mikrotik_password`.

| Variable | Default | Description |
|----------|---------|-------------|
| `mikrotik_wireguard_interface` | `wg-edge` | Interface name and rule comment prefix |
| `mikrotik_wireguard_address` | `10.99.0.2/24` | Router address in the tunnel |
| `mikrotik_wireguard_peer_public_key` | `""` | Hub public key (required for `peer`) |
| `mikrotik_wireguard_peer_endpoint` | `""` | Hub host name (required for `peer`) |
| `mikrotik_wireguard_peer_port` | `51820` | Hub UDP port |
| `mikrotik_wireguard_peer_allowed_address` | `10.99.0.1/32` | Addresses routed to the hub |
| `mikrotik_wireguard_keepalive` | `25s` | Keeps the NAT mapping open |
| `mikrotik_wireguard_allow` | `[]` | `{proto, address, port}` the hub may reach |
