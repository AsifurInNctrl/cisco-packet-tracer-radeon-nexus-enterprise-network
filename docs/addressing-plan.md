# IPv4 Addressing Plan

The base network is `192.168.10.0`. The project uses twelve consecutive /26 department/service networks across the 192.168.10.0–192.168.12.255 address space. All /26 networks use subnet mask `255.255.255.192` and provide 62 usable addresses.

| Floor | Department | VLAN | Subnet | HSRP gateway | Broadcast |
|---|---|---:|---|---|---|
| 1 | Management | 10 | `192.168.10.0/26` | `192.168.10.1` | `192.168.10.63` |
| 1 | Research | 20 | `192.168.10.64/26` | `192.168.10.65` | `192.168.10.127` |
| 1 | Human Resources | 30 | `192.168.10.128/26` | `192.168.10.129` | `192.168.10.191` |
| 2 | Marketing | 40 | `192.168.10.192/26` | `192.168.10.193` | `192.168.10.255` |
| 2 | Accounting | 50 | `192.168.11.0/26` | `192.168.11.1` | `192.168.11.63` |
| 2 | Finance | 60 | `192.168.11.64/26` | `192.168.11.65` | `192.168.11.127` |
| 3 | Logistics and Store | 70 | `192.168.11.128/26` | `192.168.11.129` | `192.168.11.191` |
| 3 | Customer Care | 80 | `192.168.11.192/26` | `192.168.11.193` | `192.168.11.255` |
| 3 | Guest Area | 90 | `192.168.12.0/26` | `192.168.12.1` | `192.168.12.63` |
| 4 | Administration | 100 | `192.168.12.64/26` | `192.168.12.65` | `192.168.12.127` |
| 4 | ICT | 110 | `192.168.12.128/26` | `192.168.12.129` | `192.168.12.191` |
| 4 | Server Room | 120 | `192.168.12.192/26` | `192.168.12.193` | `192.168.12.255` |

## Gateway and infrastructure addresses

Each department's original gateway address is retained as the HSRP virtual IP. The paired Layer-3 distribution switches have distinct physical SVI addresses ending in .2 and .3. DHCP ranges exclude network, HSRP gateway, physical SVI addresses and broadcast addresses.

## Server addresses

| Service | Address | VLAN |
|---|---|---:|
| DHCP and DNS | `192.168.12.196` | 120 |
| Email | `192.168.12.197` | 120 |
| HTTP/HTTPS | `192.168.12.198` | 120 |

The DNS domain is `radeon.local`. Internal records include `www.radeon.local`, `mail.radeon.local` and `dhcp.radeon.local`.

## Capacity note

A /26 has 62 usable addresses. Reserving three addresses for one HSRP virtual IP and two physical distribution SVI addresses leaves 59 DHCP client addresses per VLAN. A strict 60-client requirement plus static infrastructure would require a larger prefix such as /25.