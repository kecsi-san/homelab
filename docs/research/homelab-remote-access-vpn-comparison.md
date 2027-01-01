---
title: "Remote Access VPN and Tunnel Software"
type: research
status: done
scope: [k8s, aws-ec2, network]
created: 2027-01-02
updated: 2027-01-02
tags: [vpn, wireguard, tailscale, netbird, pangolin, cloudflare-tunnel, comparison]
---

# Remote Access VPN and Tunnel Software

Which WireGuard-based tool should connect the home network to the outside, now that the
home line is behind carrier-grade NAT (CGNAT) and nothing can connect in. Three needs:
relay the Minecraft server (UDP 19132) to internet players, possibly replace Cloudflare
WARP for the Windows workstation, and possibly replace the Cloudflare Tunnel in front of
the k8s cluster.

This was a short web search on 2027-01-02, not a hands-on trial. Only plain WireGuard
has been worked on in this repo (roles written, rollout paused).

---

## TL;DR

| If you want… | Choose |
|---|---|
| A tunnel that the home router can run itself | **Plain WireGuard** |
| Easy clients and Authentik login for several people | **Headscale** or **NetBird** |
| To replace Cloudflare Tunnel for public web apps | **Pangolin**, on a server where ports 80/443 are free |

**Recommended: plain WireGuard**, with the EC2 edge node as the hub and the MikroTik as
a peer. See Decision below.

---

## Constraints

| Constraint | Consequence |
|---|---|
| Home line is behind CGNAT | The home side has to dial out to a server with a public address |
| Router is a MikroTik CRS109 (`mipsbe`, 128 MB RAM, RouterOS 7.21.3) | WireGuard is built in. MikroTik offers [neither ZeroTier nor containers](https://help.mikrotik.com/docs/spaces/ROS/pages/146440194/Feature+support+based+on+architecture) for this architecture, and no Tailscale package, so other agents need a separate LAN machine |
| The only public server is the edge node (`t3a.small`, 2 GiB) | It already runs mail, Apache on 80/443 and Vault, with no staging copy |
| Players of a game server install nothing | The Minecraft relay needs a public UDP port whatever the tool |

---

## Why not a mesh VPN for the router link

A mesh VPN (Tailscale, Headscale, NetBird) gives each device an agent and a control
server that hands out keys and routes. None of those agents runs on this router. The
home network would need an always-on LAN machine as a subnet router instead, which adds
a second box to the path of every remote connection. The cluster is off on most
weekdays, so it can't be that box while it is off.

---

## Active Candidates

### Plain WireGuard

| Attribute | Detail |
|---|---|
| Control server | None |
| Router support | Native in RouterOS 7 |
| Login | Key pairs only, no single sign-on |
| Hub footprint | Kernel module plus `wireguard-tools` |
| Repo status | Roles `configure_wireguard` and `configure_mikrotik-wireguard`, playbook `ec2-wireguard.yml` |

**Pros:** Nothing new to host. Works with the router as it is. Ansible can manage both
ends, and private keys never leave their device.

**Cons:** Every peer is added by hand (or by Ansible). No web UI, groups or MFA. Losing
a laptop means removing its key on the hub.

### Headscale

| Attribute | Detail |
|---|---|
| License | BSD 3-Clause according to third-party sources; check the repository |
| Clients | Official Tailscale clients |
| Login | [OIDC](https://headscale.net/stable/ref/oidc/), with PKCE; OIDC groups can't be used in policy rules |
| LAN access | [Subnet router](https://headscale.net/stable/ref/routes/), approved on both the node and the server |
| Hosting notes | [Behind a reverse proxy](https://headscale.net/stable/ref/integration/reverse-proxy/) it needs care; the embedded relay needs UDP 3478 |

**Pros:** Good Windows client, Authentik login, self-run control server.

**Cons:** A control server to keep up on the edge, plus a subnet router at home.

### NetBird

| Attribute | Detail |
|---|---|
| License | AGPLv3 for the server parts, BSD 3-Clause for the rest |
| Login | Local users or any OIDC provider, [Authentik documented](https://netbird.io/knowledge-hub/selfhost-netbird-with-authentik) |
| Server needs | [At least 1 CPU and 2 GB of memory, TCP 443 and UDP 3478](https://docs.netbird.io/selfhosted/selfhosted-quickstart) |

**Pros:** Web dashboard and access policies, which Headscale lacks out of the box.

**Cons:** Its stated server minimum is the whole edge node, which already runs mail.

### Pangolin

A different kind of tool: a tunnelled reverse proxy with built-in login, closer to
Cloudflare Tunnel than to a VPN.

| Attribute | Detail |
|---|---|
| License | AGPLv3 (Community Edition), commercial Enterprise Edition |
| Server needs | [TCP 80 and 443, UDP 51820 and 21820](https://docs.pangolin.net/self-host/manual/docker-compose) |
| Home side | A connector that dials out, no inbound ports |
| Kubernetes | No official documentation found |

**Pros:** The closest self-hosted replacement for Cloudflare Tunnel.

**Cons:** Its ports collide with Apache (80/443) and with the WireGuard hub (51820) on
the edge. It would want its own server.

### Not looked at closely

ZeroTier (not offered for the router's architecture), Netmaker and Firezone (little
reliable comparison material in this search).

---

## Replacing Cloudflare WARP on the Windows workstation

Possible with plain WireGuard, for reaching home. It needs:

- the Windows WireGuard client, with only the home subnet routed into the tunnel
- the hub forwarding between peers, which its rules block today
- wider allow rules on the router, ideally only for Traefik and what else is needed
- DNS pointed at the MikroTik, so service names resolve to LAN addresses

Two things are lost or change. WARP also protects traffic on public Wi-Fi; WireGuard
does that only if all traffic goes through the edge, which adds NAT there and AWS data
charges. And each widening of the router rules widens what a compromised edge node, an
internet-facing mail server, could reach at home.

## Replacing the Cloudflare Tunnel in k8s

Only partly. The services are published through `cloudflared` and `external-dns`, so
they are reachable from the internet without WARP (Cloudflare Access rules were not
checked).

| Kind of service | With a VPN |
|---|---|
| Private (only the owner uses it) | VPN can replace the tunnel, and the public DNS record goes away |
| Public (for example the `kromgo` badges) | Still needs a public front end: keep `cloudflared`, or proxy through another server |

---

## Decision

**Recommended, not yet confirmed: plain WireGuard.** It is the only candidate the router
can run, it adds no service to the production edge node, and the Minecraft relay needs
nothing more. It does not rule out Headscale or NetBird later.

Keep `cloudflared` for now.

Revisit if any of these becomes true:

- several people need VPN access, or logins should go through Authentik
- the router is replaced by an `arm` or `arm64` model
- a second public server exists, which would make NetBird or Pangolin practical
