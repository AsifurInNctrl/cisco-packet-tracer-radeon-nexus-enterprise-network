CISCO PACKET TRACER PROJECT
RADEON NEXUS ENTERPRISE NETWORK — FOUR-FLOOR BANKING & INSURANCE OFFICE

Project title: Cisco Packet Tracer Project: Radeon Nexus Enterprise Network
Repository: cisco-packet-tracer-radeon-nexus-enterprise-network
Platform: Cisco Packet Tracer 8.2.1.0118

PROJECT SUMMARY
I designed and configured this four-floor enterprise network for a banking and insurance office scenario. I separated twelve departments and service zones into twelve VLANs, each with its own /26 IPv4 subnet. I used OSPF Area 0 for routing across the router and distribution layers and HSRP to provide redundant default gateways. I also included central DHCP/DNS, email and web services.

TOPOLOGY I BUILT
- 4 Cisco 2911 routers for the routed core
- 4 Cisco 3650-24PS Layer-3 distribution switches
- 12 Cisco 2960-24TT access switches
- 11 departmental wireless access points
- 3 servers for DHCP/DNS, email and HTTP/HTTPS
- PCs, laptops, printers, smartphones and tablets as end devices
- 75 Packet Tracer devices and 74 saved link records

FLOOR AND VLAN PLAN
I assigned these networks:
Floor 1: Management VLAN 10 (192.168.10.0/26), Research VLAN 20 (192.168.10.64/26), Human Resources VLAN 30 (192.168.10.128/26).
Floor 2: Marketing VLAN 40 (192.168.10.192/26), Accounting VLAN 50 (192.168.11.0/26), Finance VLAN 60 (192.168.11.64/26).
Floor 3: Logistics and Store VLAN 70 (192.168.11.128/26), Customer Care VLAN 80 (192.168.11.192/26), Guest Area VLAN 90 (192.168.12.0/26).
Floor 4: Administration VLAN 100 (192.168.12.64/26), ICT VLAN 110 (192.168.12.128/26), Server Room VLAN 120 (192.168.12.192/26).
I used subnet mask 255.255.255.192 (/26) for all twelve VLANs.

ROUTING AND REDUNDANCY I CONFIGURED
I configured OSPF process 10 in Area 0 across the four routers and four Layer-3 distribution switches. I assigned unique router IDs and used six /30 links between the routers. I connected each distribution switch to two routers using routed /30 uplinks. I configured two HSRP pairs: F1-L3/F2-L3 for VLANs 10-60 and F3-L3/F4-L3 for VLANs 70-120. I retained the department gateway addresses as HSRP virtual IPs and gave the paired switches unique physical SVI addresses.

DHCP AND SERVER SERVICES I CONFIGURED
I used 192.168.12.196 for DHCP/DNS, 192.168.12.197 for email and 192.168.12.198 for HTTP/HTTPS. I configured DHCP relay on the eleven user VLANs and created address scopes for their /26 networks. I excluded network, gateway, infrastructure and broadcast addresses from client allocation. I added internal DNS records for www.radeon.local, mail.radeon.local and dhcp.radeon.local. I enabled SMTP/POP3 for radeon.local and prepared an internal web portal. I still need to create mailbox accounts in Packet Tracer before I can test email delivery.

WIRELESS AND SECURITY SETTINGS I APPLIED
I assigned a dedicated AP and SSID to each of the eleven non-server departments. I enabled sticky MAC port security with shutdown violation mode, PortFast and BPDU Guard on edge ports. I restricted trunk VLANs, disabled unused switch ports and added interface descriptions. I configured device hostnames, local administration settings, encrypted passwords, banners and SSH-only VTY access. I must generate RSA keys in Packet Tracer before testing SSH. I replaced the original WLAN passphrases with lab-only values and will change them before reuse.

HOW I WILL VERIFY THE LAB
I will open Radeon_Nexus_Enterprise_Network_Cisco_Packet_Tracer.pkt in Packet Tracer 8.2.1 or a compatible release. I will generate RSA keys where SSH is required, replace demonstration wireless keys and create mailbox accounts. I will then follow docs/verification-checklist.md to test OSPF neighbors, HSRP failover, DHCP, DNS, wireless association, HTTP/HTTPS, email and cross-VLAN connectivity.

VALIDATION STATUS
I decoded the submitted .pkt file, inspected and edited its XML, re-encoded it, then decoded and parsed the output again. Static configuration checks covered devices, links, VLANs, routing, HSRP, DHCP scopes and security settings. I have not run Packet Tracer's live simulation engine, so runtime tests remain to be completed in Packet Tracer.

SCOPE AND LIMITATIONS I IDENTIFIED
I modelled an internal campus network. I did not include an ISP/WAN connection, NAT, Internet access, VPN or external firewall. Guest Area currently participates in inter-VLAN routing to match the supplied communication requirement; before production use, I would add guest-isolation controls. Each /26 has 62 usable addresses. Reserving the HSRP virtual gateway and two physical distribution SVI addresses leaves 59 DHCP client addresses per VLAN. I would use a larger subnet if 60 clients plus static infrastructure addresses must be supported.

PROJECT FILES
- Radeon_Nexus_Enterprise_Network_Cisco_Packet_Tracer.pkt: the editable Packet Tracer project I prepared.
- README.md / README.txt: my project overview and setup notes.
- assets/: the logical network diagram I created.
- docs/: my addressing plan, design review, device inventory and verification checklist.
