CISCO PACKET TRACER PROJECT
RADEON NEXUS ENTERPRISE NETWORK — FOUR-FLOOR BANKING & INSURANCE OFFICE

Project title: Cisco Packet Tracer Project: Radeon Nexus Enterprise Network
Repository: cisco-packet-tracer-radeon-nexus-enterprise-network
Platform: Cisco Packet Tracer 8.2.1.0118

PROJECT SUMMARY
I designed and refined a four-floor enterprise network for a banking and insurance office scenario. The network separates twelve departments and service zones into twelve VLANs and /26 IPv4 subnets. OSPF Area 0 provides dynamic routing across the router and distribution layers. HSRP provides redundant default gateways for the departmental VLANs.

TOPOLOGY INVENTORY
- 4 Cisco 2911 routers
- 4 Cisco 3650-24PS Layer-3 distribution switches
- 12 Cisco 2960-24TT access switches
- 11 departmental wireless access points
- 3 servers: DHCP/DNS, Email, and HTTP/HTTPS
- Endpoints include PCs, laptops, printers, smartphones and tablets
- 75 Packet Tracer devices and 74 saved link records

FLOOR / VLAN PLAN
Floor 1: Management VLAN 10 (192.168.10.0/26), Research VLAN 20 (192.168.10.64/26), Human Resources VLAN 30 (192.168.10.128/26).
Floor 2: Marketing VLAN 40 (192.168.10.192/26), Accounting VLAN 50 (192.168.11.0/26), Finance VLAN 60 (192.168.11.64/26).
Floor 3: Logistics and Store VLAN 70 (192.168.11.128/26), Customer Care VLAN 80 (192.168.11.192/26), Guest Area VLAN 90 (192.168.12.0/26).
Floor 4: Administration VLAN 100 (192.168.12.64/26), ICT VLAN 110 (192.168.12.128/26), Server Room VLAN 120 (192.168.12.192/26).
All department networks use subnet mask 255.255.255.192 (/26).

ROUTING AND REDUNDANCY
OSPF process 10 in Area 0 is configured across four routers and four Layer-3 switches. Six /30 links form the routed router mesh; eight additional /30 links connect each distribution switch to two routers. F1-L3/F2-L3 provide HSRP gateways for VLANs 10-60. F3-L3/F4-L3 provide HSRP gateways for VLANs 70-120. The original gateway addresses are retained as virtual IPs; paired switches use distinct physical SVI addresses.

DHCP AND SERVER SERVICES
The DHCP/DNS server is 192.168.12.196, the Email server is 192.168.12.197, and the HTTP/HTTPS server is 192.168.12.198. Department SVIs relay DHCP requests to the central DHCP server. DNS records include www.radeon.local, mail.radeon.local and dhcp.radeon.local. The web server hosts an internal Radeon Nexus portal. SMTP/POP3 are enabled for radeon.local; create mailbox users in Packet Tracer's Email service panel before testing email.

WIRELESS AND SECURITY
Eleven departments have dedicated wireless networks. The public copy uses replacement lab-only wireless keys. I configured sticky MAC port security with shutdown violation mode, PortFast, BPDU Guard, VLAN names, restricted trunks, disabled unused access ports, device hostnames, local administration settings, encrypted passwords, banners, and SSH-only VTY access. Generate RSA keys on the devices in Packet Tracer before testing SSH. Do not publish or reuse lab credentials.

VALIDATION
The enhanced .pkt was decoded, edited, re-encoded, decoded again and passed authentication, compression, XML parsing and static configuration checks. Live Packet Tracer simulation tests were not run in this environment. Follow docs/verification-checklist.md to test OSPF, HSRP, DHCP, DNS, wireless, email, HTTPS and cross-VLAN pings.

LIMITATIONS
The design does not include an ISP/WAN, NAT, Internet routing, VPN, firewall or external connectivity. Guest Area currently participates in inter-VLAN routing to satisfy the assignment communication requirement; isolate it with ACL/firewall policy before any real deployment. A /26 has 62 usable addresses; after reserving an HSRP virtual gateway and two physical distribution SVI addresses, 59 client addresses remain per VLAN. Use a larger subnet if a strict 60-client capacity plus static infrastructure is required.

FILES
- Radeon_Nexus_Enterprise_Network_Cisco_Packet_Tracer.pkt: editable Packet Tracer project.
- README.md / README.txt: project overview and setup.
- assets/: original topology screenshot and simplified network diagram.
- docs/: design review, device inventory, and testing checklist.
