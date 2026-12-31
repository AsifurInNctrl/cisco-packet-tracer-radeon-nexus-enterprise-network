# IPv4 Addressing Plan I Created

I used `192.168.10.0` as the base network and divided the address space into twelve /26 department and service networks. I used subnet mask `255.255.255.192`, which provides 62 usable host addresses in each subnet.

| Floor | Department | VLAN | Subnet I assigned | HSRP gateway | Broadcast |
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

I retained the original gateway addresses as HSRP virtual IPs. I assigned distinct physical SVI addresses ending in .2 and .3 to the paired Layer-3 distribution switches. I excluded the network address, HSRP gateway, physical SVI addresses and broadcast address from DHCP client allocation.

## Server addresses I assigned

| Service | Address | VLAN |
|---|---|---:|
| DHCP and DNS | `192.168.12.196` | 120 |
| Email | `192.168.12.197` | 120 |
| HTTP/HTTPS | `192.168.12.198` | 120 |

I used `radeon.local` as the internal DNS/email domain and added records for `www.radeon.local`, `mail.radeon.local` and `dhcp.radeon.local`.

## Capacity calculation

Each /26 subnet has 62 usable addresses. I reserved three addresses for the HSRP virtual gateway and the two physical distribution SVIs, leaving 59 addresses for DHCP clients in each VLAN. If I need to support 60 client devices plus additional static infrastructure addresses, I would change that VLAN to a larger subnet such as /25.
