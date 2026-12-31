# Design Review and Improvements

## Original design

The submitted topology models a four-floor enterprise office for a banking and insurance business. It includes twelve department/service VLANs, four routers, four Layer-3 distribution switches, twelve access switches, eleven wireless access points and three servers.

## Design decisions

- **Hierarchical campus layout:** access switches connect endpoints; distribution switches provide inter-VLAN routing; the four-router core offers routed alternate paths.
- **Twelve VLANs:** each department or service zone has its own Layer-2 broadcast domain and /26 IPv4 subnet.
- **OSPF Area 0:** the router mesh and distribution uplinks exchange routes dynamically.
- **HSRP:** each distribution pair provides a shared virtual default gateway to its VLANs.
- **DHCP relay:** Layer-3 VLAN interfaces forward DHCP requests to the central server at `192.168.12.196`.
- **Wireless access:** eleven departments have a dedicated AP and SSID. The server room is wired.
- **Central services:** DHCP/DNS, SMTP/POP3 email and HTTP/HTTPS are provided from the server room.

## Changes made to the saved Packet Tracer project

1. Assigned unique OSPF router IDs to the four routers.
2. Corrected duplicate SVI addresses on distribution pairs. Original gateway addresses are now HSRP virtual IPs; physical switches use distinct .2 and .3 addresses.
3. Added HSRP priorities and preemption on primary distribution switches.
4. Made user-facing VLAN SVIs passive in OSPF while keeping routed uplinks active for neighbor formation.
5. Added VLAN names and restricted trunk VLAN lists.
6. Added interface descriptions and shut down unused access-switch ports.
7. Enabled sticky MAC port security with shutdown violation mode on endpoint/server access ports. AP-facing ports allow more MAC addresses to account for wireless clients behind each AP.
8. Enabled PortFast and BPDU Guard on edge ports.
9. Corrected central DHCP scopes to stop before each subnet broadcast address and reserve gateway/core addresses.
10. Replaced original wireless passphrases with lab-only values and updated saved wireless client profiles with the correct gateway and DNS.
11. Added internal DNS records for `www.radeon.local`, `mail.radeon.local` and `dhcp.radeon.local`.
12. Set the email domain to `radeon.local` and kept SMTP/POP3 enabled.
13. Replaced the HTTPS server's default landing page with a Radeon Nexus internal portal.
14. Added local-user, enable-secret, password-encryption, banner, hostname, domain and SSH VTY settings.

## Security and deployment notes

- Credentials and WLAN keys in a simulation file are lab examples only. Replace them before reuse and do not use them in production.
- IOS RSA keys must be generated on the device. After opening the Packet Tracer file, run `crypto key generate rsa` on routers and distribution switches where SSH is required, then select 1024 bits.
- The Email service needs mailbox accounts created in Packet Tracer before SMTP/POP3 tests can succeed.
- Guest Area currently participates in inter-VLAN routing to match the assignment's connectivity requirement. A production banking/insurance network should isolate guest traffic using an explicit ACL/firewall policy.
- A /26 provides 62 usable addresses. After reserving one HSRP virtual gateway and two physical distribution SVI addresses, 59 DHCP client addresses remain. A strict requirement for 60 client endpoints plus static infrastructure calls for a larger subnet such as /25.

## Validation boundary

I decoded the submitted .pkt, parsed its XML, updated saved settings and re-encoded it. The resulting file was decoded again to check authentication, compression, XML parsing and static configuration assertions. I did not run Packet Tracer's GUI simulation engine. OSPF neighbor state, HSRP failover, DHCP allocation, wireless association, email delivery, HTTPS access and cross-VLAN ping tests still need to be completed in Packet Tracer.