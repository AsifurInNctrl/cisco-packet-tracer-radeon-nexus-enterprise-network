# Packet Tracer Verification Checklist

Open `Radeon_Nexus_Enterprise_Network_Cisco_Packet_Tracer.pkt` in Cisco Packet Tracer 8.2.1 or a compatible release. Complete the following tests in Realtime or Simulation mode.

## 1. Core routing and OSPF

- [ ] On each router, run `show ip interface brief` and confirm used routed links are up/up.
- [ ] Run `show ip ospf neighbor` and confirm adjacencies with the other routers and distribution switches.
- [ ] Run `show ip route ospf` and confirm the twelve department /26 networks are learned.
- [ ] Confirm unique router IDs, OSPF process 10 and Area 0.
- [ ] Generate RSA keys and test SSH where remote management is configured.

## 2. HSRP and distribution

- [ ] On F1-L3/F2-L3, run `show standby brief` and verify VLANs 10–60 use the intended virtual gateways.
- [ ] On F3-L3/F4-L3, run `show standby brief` and verify VLANs 70–120 use the intended virtual gateways.
- [ ] Confirm F1-L3 and F3-L3 are initially Active and their partners are Standby.
- [ ] Disable a distribution switch or one of its uplinks in a controlled test and verify failover.
- [ ] Confirm there are no duplicate physical SVI addresses.

## 3. VLANs and access security

- [ ] Run `show vlan brief` on switches and confirm VLAN names and access-port membership.
- [ ] Run `show interfaces trunk` and confirm only intended VLANs traverse each trunk.
- [ ] Run `show port-security` and inspect sticky MAC learning and shutdown violation mode.
- [ ] Confirm AP-facing port MAC limits allow the associated wireless clients.
- [ ] Confirm unused switch ports are administratively down.

## 4. DHCP and DNS

- [ ] Renew DHCP on at least one client in each VLAN and confirm it receives an address from the correct /26.
- [ ] Confirm the default gateway is the relevant HSRP virtual IP.
- [ ] Confirm DNS points to `192.168.12.196`.
- [ ] Confirm the central DHCP server has twelve scopes and excludes broadcast addresses.
- [ ] Resolve `www.radeon.local` to `192.168.12.198`, `mail.radeon.local` to `192.168.12.197`, and `dhcp.radeon.local` to `192.168.12.196`.

## 5. Wireless

- [ ] Confirm each of the eleven APs advertises its department SSID.
- [ ] Replace lab-only wireless keys if reusing the project.
- [ ] Associate laptops, tablets and smartphones with their intended AP.
- [ ] Confirm wireless clients receive the correct DHCP address, gateway and DNS settings.

## 6. Servers and application tests

- [ ] Browse to `http://www.radeon.local` and `https://www.radeon.local`.
- [ ] Create at least two mailboxes under `radeon.local` in the Email server service panel.
- [ ] Configure two endpoint email clients and send a test message using SMTP/POP3.
- [ ] Confirm the DHCP/DNS, Email and HTTPS servers are reachable from authorized VLANs.

## 7. End-to-end connectivity

- [ ] Ping the HSRP default gateway from a wired host in each VLAN.
- [ ] Ping endpoints in different departments to verify routing.
- [ ] Test wireless-to-wired server and wired-to-wireless client communication.
- [ ] Repeat connectivity tests after a router-link or distribution-switch failure.
- [ ] Decide whether Guest Area should be isolated before real deployment.

**Current status:** Static file/configuration checks were completed during preparation. Live Packet Tracer simulation tests remain to be completed by opening the .pkt and following this checklist.