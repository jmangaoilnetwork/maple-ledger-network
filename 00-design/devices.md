# Devices

Models assume Packet Tracer 2911 routers (three Gigabit ports) and 2960-24TT switches. Confirm port counts for any other model before cabling.

| Device | Packet Tracer type | Role |
|---|---|---|
| HQ-DS1, HQ-DS2 | Switch 2960-24TT | Layer 2 distribution; STP roots; EtherChannel |
| HQ-ACC1, HQ-ACC2 | Switch 2960-24TT | Layer 2 access |
| HQ-TRANSIT-SW | Switch 2960-24TT | Layer 2 only; joins GW1, GW2 and EDGE (access ports, VLAN 900); no management address |
| HQ-GW1, HQ-GW2 | Router 2911 | Gateway pair: subinterfaces, HSRP, DHCP relay, ACLs, OSPF |
| HQ-EDGE | Router 2911 | OSPF, NAT/PAT, DMZ, ISP uplink |
| ISP-RTR | Router 2911 | Simulated Internet router |
| BR-A-RTR | Router 2911 | Branch router: router-on-a-stick, DHCP, two WAN links |
| BR-A-SW | Switch 2960-24TT | Branch layer 2 switch |
| USER-PC1, USER-PC2, PAY-TERM1, ADMIN-PC | PC-PT | HQ clients and terminals |
| BR-USER-PC, BR-PAY-TERM, BR-GUEST-PC | PC-PT | Branch clients |
| DHCP-DNS-SRV, APP-SRV, PAY-SRV, MGMT-SRV | Server-PT | HQ servers (DHCP/DNS, application, payment, syslog/TFTP/FTP) |
| DMZ-WEB | Server-PT | Public web server (HTTP on) |
| INET-HOST | Server-PT | Simulated Internet web site (HTTP on) |
| HQ-AP-CORP, HQ-AP-GUEST | AccessPoint-PT | Wireless (M7) |
