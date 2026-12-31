# My Network Design Review and Improvements

## Project I designed

I designed this four-floor enterprise network for a banking and insurance office scenario. My topology includes twelve department/service VLANs, four routers, four Layer-3 distribution switches, twelve access switches, eleven wireless access points and three servers.

## Design decisions I made

- **Hierarchical campus layout:** I used access switches to connect endpoints, distribution switches to provide inter-VLAN routing, and four routers to form the routed core.
- **Twelve VLANs:** I assigned each department or service zone its own Layer-2 broadcast domain and /26 IPv4 subnet.
- **OSPF Area 0:** I used OSPF so the router mesh and distribution uplinks can exchange routes dynamically.
- **HSRP:** I paired the distribution switches so each department can use a shared virtual default gateway.
- **DHCP relay:** I configured Layer-3 VLAN interfaces to forward client DHCP requests to the central server at `192.168.12.196`.
- **Wireless access:** I assigned one dedicated AP and SSID to each of the eleven non-server departments.
- **Central services:** I included DHCP/DNS, SMTP/POP3 email and HTTP/HTTPS services in the server room.

## Improvements I made to the Packet Tracer file

1. I assigned unique OSPF router IDs to the four routers.
2. I corrected duplicate SVI addresses on the distribution pairs. I retained the original gateway addresses as HSRP virtual IPs and assigned distinct .2 and .3 physical addresses to the paired switches.
3. I configured HSRP priorities and preemption on the primary distribution switches.
4. I made user-facing VLAN SVIs passive in OSPF while keeping the routed uplinks active for neighbor formation.
5. I named the VLANs and restricted trunk links to the VLANs required on each link.
6. I added interface descriptions and shut down unused access-switch ports.
7. I enabled sticky MAC port security with shutdown violation mode on endpoint/server access ports. I allowed AP-facing ports to learn more MAC addresses to account for wireless clients behind each AP.
8. I enabled PortFast and BPDU Guard on edge ports.
9. I corrected the central DHCP scopes so client ranges stop before each subnet's broadcast address and exclude gateway/core addresses.
10. I replaced the original wireless passphrases with lab-only values and updated the saved wireless client profiles with the relevant gateway and DNS settings.
11. I added internal DNS records for `www.radeon.local`, `mail.radeon.local` and `dhcp.radeon.local`.
12. I set the email domain to `radeon.local` and kept SMTP/POP3 enabled.
13. I replaced the web server's default landing page with a Radeon Nexus internal portal.
14. I added local-user, enable-secret, password-encryption, banner, hostname, domain and SSH VTY settings.

## Security and deployment notes I identified

- I used demonstration credentials and WLAN keys for the lab. I will replace them before reusing the project and will not use them in production.
- IOS RSA keys must be generated on the device. I will run `crypto key generate rsa` on routers and distribution switches where I need SSH, then select 1024 bits.
- I still need to create mailbox accounts in Packet Tracer's Email service before I can test SMTP/POP3.
- I currently allow Guest Area to participate in inter-VLAN routing to match the assignment's connectivity requirement. Before production use, I would isolate guest traffic with an explicit ACL/firewall policy.
- Each /26 provides 62 usable addresses. After I reserve one HSRP virtual gateway and two physical distribution SVI addresses, 59 DHCP client addresses remain. I would use a /25 if I needed 60 client endpoints plus static infrastructure.

## Validation work I completed and tests I still need to run

I decoded the submitted .pkt file, parsed its XML, updated the saved settings and re-encoded it. I decoded the resulting file again to check its authentication, compression and XML structure, and I ran static configuration checks.

I have **not** run Packet Tracer's GUI simulation engine. I still need to check OSPF neighbor state, HSRP failover, DHCP allocation, wireless association, email delivery, HTTPS access and cross-VLAN connectivity in Packet Tracer.
