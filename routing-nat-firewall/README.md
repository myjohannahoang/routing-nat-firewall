# IPv4 Routing, NAT, and Windows Firewall

**Course:** COMP2150 — Network Administration  
**School:** Wentworth Institute of Technology  
**Tools:** Windows Server 2022 (×2), Windows 11 Enterprise, VMware Workstation Pro

---

## Overview

Configured a Windows Server 2022 VM as a full IP gateway router connecting
two isolated subnets to a simulated Internet, implementing NAT, a DHCP Relay
Agent, Destination NAT (port forwarding), and scoped Windows Firewall rules —
building a multi-subnet virtualized network from scratch.

---

## Network Architecture

![Network Topology](screenshots/network-topology-diagram.png)

| VM | Role | Network(s) |
|----|------|-----------|
| router.comp2150 | Gateway router | VMnet8 (WAN), VMnet6 (Server LAN), VMnet7 (Client LAN) |
| server.comp2150 | AD DS / DHCP / DNS | VMnet6 — 192.168.100.0/24 |
| client | Domain workstation | VMnet7 — 192.168.200.0/24 |

---

## What I Did

**Virtual Network Design**
- Reconfigured VMware virtual switches to create three isolated networks:
  VMnet8 (WAN/Internet, 192.168.255.0/24), VMnet6 (Server LAN,
  192.168.100.0/24), and VMnet7 (Client LAN, 192.168.200.0/24)
- Added two additional virtual NICs to the router VM, giving it one
  interface on each network — equivalent to installing two extra physical
  NICs in a server

**Router VM Configuration via PowerShell**
- Renamed network adapters using `Rename-NetAdapter` for clarity (WAN,
  Server LAN, Client LAN)
- Renamed the computer using `Rename-Computer` and rebooted
- Assigned static IPs to all three interfaces using `New-NetIPAddress`:
  - WAN: 192.168.255.254/24, gateway 192.168.255.2
  - Server LAN: 192.168.100.254/24
  - Client LAN: 192.168.200.254/24
- Installed the Routing role and supporting tools entirely via PowerShell
  cmdlets (`Import-Module ServerManager`, `Add-WindowsFeature Routing`,
  `Add-WindowsFeature NPAS`, `Add-WindowsFeature RSAT-RemoteAccess`)
- Enabled ICMP echo replies using `Set-NetFirewallRule` to allow ping-based
  connectivity testing

**Routing and NAT**
- Configured the router VM as an IP gateway using Routing and Remote Access,
  enabling both LAN routing and NAT
- Verified cross-subnet routing by successfully pinging the router from the
  server VM (192.168.100.254) and pinging the server from the client VM
  across subnet boundaries

**DHCP Relay Agent**
- Configured a DHCP Relay Agent on the Client LAN interface to forward DHCP
  broadcast requests from 192.168.200.0/24 to the DHCP server at
  192.168.100.3 — solving the problem that DHCP broadcasts don't cross
  router boundaries
- Added a new DHCP scope on the server (192.168.200.4–192.168.200.253) with
  the correct router (192.168.200.254) and DNS server (192.168.100.3) scope
  options for the client subnet
- Verified the client received an address in the new scope via `ipconfig /renew`

**Destination NAT (Port Forwarding)**
- Configured two layers of DNAT to route external DNS queries to the internal
  DNS server:
  1. VMware NAT: forwarded UDP port 53 from the host machine to the router VM
     at 192.168.255.254
  2. Windows Router DNAT: forwarded UDP port 53 arriving at the router's WAN
     interface to the DNS server at 192.168.100.3
- Verified end-to-end by running `nslookup server.comp2150.private <laptop-IP>`
  from the host laptop — the query successfully traversed two NAT layers and
  returned 192.168.100.3

**Windows Firewall — Scope Restriction**
- Modified the DNS inbound firewall rule on the server VM to restrict the
  Remote IP address scope to 192.168.100.0/24 only, blocking DNS queries
  from outside the LAN
- Verified the restriction worked: the same `nslookup` query from the laptop
  now timed out, while DNS queries from inside the LAN (via the router VM)
  continued to succeed

---

## Key Concepts Demonstrated

- **IP routing** — forwarding packets between separate subnets using a
  multi-homed server as a gateway router
- **Network Address Translation (NAT)** — masquerading private subnet
  addresses behind a single public IP for outbound traffic
- **Destination NAT / port forwarding** — directing inbound traffic on a
  specific port to an internal server, enabling external access to private
  services
- **DHCP relay** — bridging DHCP broadcast requests across router boundaries
  so a single DHCP server can serve multiple subnets
- **Multi-subnet DHCP scoping** — configuring separate address pools with
  correct gateway and DNS options for each subnet
- **PowerShell server administration** — managing roles, network adapters,
  and firewall rules entirely via cmdlets without the GUI
- **Firewall scope restriction** — limiting which source IP addresses are
  permitted to reach a service, enforcing network-boundary access control
- **Defense in depth** — applying firewall restrictions at the server itself
  rather than relying solely on perimeter controls

---

## Screenshots

| # | Description |
|---|-------------|
| [Screenshot 1](screenshots/screenshot1-router-three-nics.png) | Router VM settings showing three NICs on VMnet8, VMnet6, VMnet7 |
| [Screenshot 2](screenshots/screenshot2-router-ipconfig-all.png) | Router `ipconfig /all` confirming all three interfaces with correct IPs |
| [Screenshot 3](screenshots/screenshot3-add-routing-role.png) | `Add-WindowsFeature Routing` showing Success exit code |
| [Screenshot 4](screenshots/screenshot4-server-ping-router.png) | Server VM pinging 192.168.100.254 — 4 successful replies |
| [Screenshot 5](screenshots/screenshot5-client-dhcp-renew.png) | Client `ipconfig /renew` receiving 192.168.200.4 via DHCP relay |
| [Screenshot 6](screenshots/screenshot6-ping-server-from-client.png) | Client pinging server across subnet boundary — routing confirmed |
| [Screenshot 7](screenshots/screenshot7-laptop-ipconfig.png) | Host laptop `ipconfig` showing IP address used for DNAT testing |
| [Screenshot 8](screenshots/screenshot8-firewall-scope-restriction.png) | DNS firewall rule Scope tab with remote IP restricted to 192.168.100.0/24 |
| [Screenshot 9](screenshots/screenshot9-nslookup-success.png) | `nslookup` from laptop resolving server.comp2150.private via double NAT |
| [Screenshot 10](screenshots/screenshot10-nslookup-blocked.png) | `nslookup` from laptop timing out after firewall scope restriction applied |
