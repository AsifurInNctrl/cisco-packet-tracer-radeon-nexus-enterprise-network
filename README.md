# Cisco Packet Tracer Project: Radeon Nexus Enterprise Network

**Project type:** Four-floor enterprise LAN for a banking and insurance office  
**Platform:** Cisco Packet Tracer 8.2.1.0118  
**Technologies:** VLANs, IPv4 subnetting, OSPF, HSRP, DHCP relay, wireless LAN, port security, SSH, DNS, HTTP/HTTPS and email services

I designed and configured this four-floor enterprise network as a Cisco Packet Tracer project. I divided the office into twelve departmental and service VLANs, planned a separate /26 IPv4 subnet for each VLAN, and used a hierarchical core-distribution-access design. I configured OSPF for routing between the core and distribution layers and HSRP to provide redundant default gateways. I also included central DHCP/DNS, email and web services.

## Network overview

![Logical overview of the Radeon Nexus network I designed](assets/network-overview.svg)

### Architecture I designed

| Layer | Devices I used | Purpose |
|---|---|---|
| Core | 4 Cisco 2911 routers | Routed core links and OSPF Area 0 |
| Distribution | 4 Cisco 3650-24PS multilayer switches | SVIs, inter-VLAN routing, HSRP and DHCP relay |
| Access | 12 Cisco 2960-24TT switches | Department endpoint connections, AP connections and uplinks |
| Wireless | 11 access points | Dedicated wireless access for each non-server department |
| Services | 3 servers | DHCP/DNS, email, and HTTP/HTTPS |

My saved topology contains **75 Packet Tracer devices** and **74 saved link records**.

## Floors, departments and VLANs

I assigned a separate VLAN and /26 subnet to each department or service zone.

| Floor | Department / zone | VLAN | Subnet |
|---|---|---:|---|
| 1 | Management | 10 | `192.168.10.0/26` |
| 1 | Research | 20 | `192.168.10.64/26` |
| 1 | Human Resources | 30 | `192.168.10.128/26` |
| 2 | Marketing | 40 | `192.168.10.192/26` |
| 2 | Accounting | 50 | `192.168.11.0/26` |
| 2 | Finance | 60 | `192.168.11.64/26` |
| 3 | Logistics and Store | 70 | `192.168.11.128/26` |
| 3 | Customer Care | 80 | `192.168.11.192/26` |
| 3 | Guest Area | 90 | `192.168.12.0/26` |
| 4 | Administration | 100 | `192.168.12.64/26` |
| 4 | ICT | 110 | `192.168.12.128/26` |
| 4 | Server Room | 120 | `192.168.12.192/26` |

I used subnet mask `255.255.255.192 (/26)` for all twelve networks. Each /26 contains 64 addresses, including 62 usable host addresses.

## Routing and gateway redundancy I configured

- I configured OSPF process 10 in Area 0 across four routers and four Layer-3 distribution switches.
- I assigned unique router IDs to the four routers and used six routed point-to-point links between them.
- I connected each distribution switch to two routers using routed /30 uplinks.
- I grouped the distribution switches into two HSRP pairs to provide default-gateway redundancy.
- I retained the original department gateway addresses as HSRP virtual IPs and assigned unique physical SVI addresses to the paired switches.
- I made the user-facing VLAN SVIs passive in OSPF while keeping the routed uplinks available for OSPF neighbor relationships.

| HSRP group | Primary switch | Secondary switch | VLANs |
|---|---|---|---|
| Distribution pair 1 | F1-L3 | F2-L3 | 10–60 |
| Distribution pair 2 | F3-L3 | F4-L3 | 70–120 |

## DHCP and server services I configured

| Service | Device | Address | My purpose for it |
|---|---|---|---|
| DHCP and DNS | DHCP Server | `192.168.12.196` | Central address assignment and internal name resolution |
| Email | EMAIL Server | `192.168.12.197` | SMTP and POP3 for `radeon.local` |
| Web | HTTPS Server | `192.168.12.198` | Internal HTTP/HTTPS portal |

I configured DHCP relay on the eleven user VLANs so clients can request addresses from the central DHCP server. I created DHCP scopes for the departmental /26 networks and excluded network, gateway, infrastructure and broadcast addresses from client allocation. I added internal DNS records for `www.radeon.local`, `mail.radeon.local` and `dhcp.radeon.local`.

I enabled SMTP/POP3 services for the `radeon.local` domain. I still need to create mailbox accounts in Packet Tracer's Email service panel before I can test message delivery.

## Wireless and endpoint security I implemented

I assigned a dedicated access point and SSID to each of the eleven non-server departments: Management, Research, Human Resources, Marketing, Accounting, Finance, Logistics and Store, Customer Care, Guest Area, Administration and ICT. I kept the server room wired.

I also applied these switch and device settings:
- I named the VLANs and added interface descriptions to make the configuration easier to read.
- I restricted trunk links to the VLANs required on each link.
- I enabled sticky MAC port security with violation mode set to `shutdown`.
- I allowed higher MAC address limits on AP-facing switch ports to account for wireless clients connected through each access point.
- I enabled PortFast and BPDU Guard on edge ports.
- I administratively shut down unused access-switch ports.
- I configured device hostnames, local administrative users, enable secrets, password encryption, login banners and disabled DNS lookup.
- I prepared SSH-only VTY access on routers and distribution switches.

IOS generates RSA key pairs on the device. I therefore need to generate the keys in Packet Tracer before testing SSH. I replaced the original wireless passphrases with lab-only values; I will change these before reusing the project.

## How I will open and verify my project

1. I will open `Radeon_Nexus_Enterprise_Network_Cisco_Packet_Tracer.pkt` in Cisco Packet Tracer 8.2.1 or a compatible release.
2. I will generate RSA keys on the devices where I want to test SSH management.
3. I will replace the demonstration wireless credentials if I reuse the lab.
4. I will create mailbox accounts on the Email server under `radeon.local`.
5. I will work through [my verification checklist](docs/verification-checklist.md) to test OSPF neighbors, HSRP, DHCP, DNS, wireless association, HTTP/HTTPS, email and inter-VLAN connectivity.

Commands I plan to use include `show ip ospf neighbor`, `show ip route`, `show standby brief`, `show ip dhcp binding`, `show vlan brief`, `show interfaces trunk` and `show port-security`.

## Scope and limitations I identified

I designed this as an internal campus network. I did not include an ISP/WAN connection, NAT, Internet access, a VPN to another office or an external firewall. I currently allow Guest Area to participate in inter-VLAN routing to match the supplied communication requirement. Before treating this as a production banking or insurance design, I would add a defined guest-isolation policy and suitable firewall controls.

A /26 contains 62 usable addresses. After I reserve one HSRP virtual gateway and two physical distribution SVI addresses, 59 DHCP client addresses remain in each VLAN. This is close to the brief's approximately 60-user target; to support 60 clients plus additional static infrastructure addresses, I would use a larger subnet such as /25.

## What I have validated so far

I decoded the submitted Packet Tracer file, inspected and updated its XML configuration, re-encoded it, and checked that I could decode and parse the resulting file again. My static checks covered the device and link counts, VLANs, routing, HSRP, DHCP scopes and security settings.

I have **not** run the Packet Tracer live simulation engine as part of this preparation. I still need to test DHCP allocation, OSPF adjacency, HSRP failover, wireless association, server access and end-to-end pings in Packet Tracer before I describe the network as fully validated.

## Files I included in this repository

```text
.
├── Radeon_Nexus_Enterprise_Network_Cisco_Packet_Tracer.pkt
├── README.md
├── README.txt
├── .gitattributes
├── .gitignore
├── assets/
│   └── network-overview.svg
└── docs/
    ├── addressing-plan.md
    ├── design-review.md
    ├── device-inventory.csv
    └── verification-checklist.md
```

I included the editable Packet Tracer project, a logical network diagram, the IPv4 addressing plan, my design review, an inventory of the devices and a checklist I can use to validate the simulation.

---

**Project title:** Cisco Packet Tracer Project: Radeon Nexus Enterprise Network  
**Repository:** `cisco-packet-tracer-radeon-nexus-enterprise-network`
