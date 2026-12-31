# Packet Tracer Verification Checklist I Will Use

I will open `Radeon_Nexus_Enterprise_Network_Cisco_Packet_Tracer.pkt` in Cisco Packet Tracer 8.2.1 or a compatible release and use this checklist to verify my configuration. These checks are planned; I have not marked them complete because I have not run the live simulation tests yet.

## 1. Core routing and OSPF

- [ ] I will run `show ip interface brief` on each router and confirm that the routed links are up/up.
- [ ] I will run `show ip ospf neighbor` and confirm the expected adjacencies with the other routers and distribution switches.
- [ ] I will run `show ip route ospf` and confirm that the twelve department /26 networks are learned.
- [ ] I will confirm the unique router IDs, OSPF process 10 and Area 0.
- [ ] I will generate RSA keys and test SSH on the devices where I configured remote management.

## 2. HSRP and distribution

- [ ] I will run `show standby brief` on F1-L3/F2-L3 and verify the virtual gateways for VLANs 10–60.
- [ ] I will run `show standby brief` on F3-L3/F4-L3 and verify the virtual gateways for VLANs 70–120.
- [ ] I will confirm that F1-L3 and F3-L3 are initially Active and their partners are Standby.
- [ ] I will disable a distribution switch or one of its uplinks in a controlled test and verify that HSRP failover works.
- [ ] I will confirm that the paired distribution switches do not have duplicate physical SVI addresses.

## 3. VLANs and access security

- [ ] I will run `show vlan brief` on the switches and confirm VLAN names and access-port membership.
- [ ] I will run `show interfaces trunk` and confirm that only the intended VLANs traverse each trunk.
- [ ] I will run `show port-security` and inspect sticky MAC learning and shutdown violation mode.
- [ ] I will confirm that AP-facing port MAC limits allow the connected wireless clients.
- [ ] I will confirm that unused switch ports are administratively down.

## 4. DHCP and DNS

- [ ] I will renew DHCP on at least one client in each VLAN and confirm it receives an address from the correct /26.
- [ ] I will confirm that each client receives the relevant HSRP virtual IP as its default gateway.
- [ ] I will confirm that clients use `192.168.12.196` for DNS.
- [ ] I will confirm that the central DHCP server has twelve scopes and that the scopes exclude broadcast addresses.
- [ ] I will resolve `www.radeon.local` to `192.168.12.198`, `mail.radeon.local` to `192.168.12.197`, and `dhcp.radeon.local` to `192.168.12.196`.

## 5. Wireless

- [ ] I will confirm that each of the eleven APs advertises its department SSID.
- [ ] I will replace the lab-only wireless keys before reusing the project.
- [ ] I will associate laptops, tablets and smartphones with their intended AP.
- [ ] I will confirm that wireless clients receive the correct DHCP address, gateway and DNS settings.

## 6. Servers and application tests

- [ ] I will browse to `http://www.radeon.local` and `https://www.radeon.local`.
- [ ] I will create at least two mailboxes under `radeon.local` in the Email server service panel.
- [ ] I will configure two endpoint email clients and send a test message using SMTP/POP3.
- [ ] I will confirm that the DHCP/DNS, Email and HTTPS servers are reachable from the VLANs intended to access them.

## 7. End-to-end connectivity

- [ ] I will ping the HSRP default gateway from a wired host in each VLAN.
- [ ] I will ping endpoints in different departments to verify inter-VLAN routing.
- [ ] I will test wireless-to-wired server access and wired-to-wireless client communication.
- [ ] I will repeat connectivity tests after a controlled router-link or distribution-switch failure.
- [ ] I will review whether Guest Area needs isolation before treating the design as production-ready.

**Current status:** I have completed static checks on the Packet Tracer file and its saved configuration. I still need to open the project in Packet Tracer and complete the live tests above.
