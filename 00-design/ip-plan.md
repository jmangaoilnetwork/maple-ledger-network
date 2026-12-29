# IP, VLAN and addressing plan

## HQ VLANs

| VLAN | Name | Subnet | Gateway (HSRP virtual IP) | Notes |
|---|---|---|---|---|
| 10 | USERS | 10.1.10.0/24 | 10.1.10.1 | DHCP. GW1 .2, GW2 .3 (same pattern in every VLAN) |
| 20 | SERVERS | 10.1.20.0/24 | 10.1.20.1 | Static servers; DHCP/DNS .10, APP-SRV .20 |
| 30 | PAYMENT | 10.1.30.0/24 | 10.1.30.1 | PAY-SRV .10; terminals by DHCP .100-.199 |
| 50 | GUEST | 10.1.50.0/24 | 10.1.50.1 | DHCP; Internet only |
| 99 | MGMT | 10.1.99.0/24 | 10.1.99.1 | DS1 .4, DS2 .5, ACC1 .11, ACC2 .12, MGMT-SRV .10, ADMIN-PC .20 |
| 999 | NATIVE/PARKING | none | none | Native VLAN for trunks; unused ports shut down here |
| 900 | TRANSIT | none | none | Access VLAN on HQ-TRANSIT-SW |
| DMZ | DMZ (routed) | 10.1.100.0/24 | EDGE .1 | Dedicated EDGE interface; DMZ-WEB .10 |

## Branch-A (VLSM inside 10.2.10.0/24)

| VLAN | Name | Subnet | Gateway | Usable hosts |
|---|---|---|---|---|
| 10 | USERS | 10.2.10.0/25 | 10.2.10.1 | 126 |
| 30 | PAYMENT | 10.2.10.128/26 | 10.2.10.129 | 62 |
| 99 | MGMT | 10.2.10.192/27 | 10.2.10.193 | 30 (BR-A-SW .194) |
| 50 | GUEST | 10.2.10.224/27 | 10.2.10.225 | 30 |

## Links and loopbacks

| Link or interface | Subnet | Addresses |
|---|---|---|
| Transit LAN (GW1, GW2, EDGE via TRANSIT-SW) | 10.255.0.0/29 | GW1 .1, GW2 .2, EDGE .3 |
| GW1 to BR-A (primary) | 10.255.1.0/30 | GW1 .1, BR-A .2 |
| GW2 to BR-A (backup, higher OSPF cost) | 10.255.1.4/30 | GW2 .5, BR-A .6 |
| EDGE to ISP | 203.0.113.0/29 | ISP .1, EDGE .2, DMZ-WEB static NAT .3 |
| Behind ISP-RTR | 198.51.100.0/24 | ISP-RTR .1, INET-HOST .10 |
| Loopbacks (router IDs, /32) | 10.255.255.x | GW1 .1, GW2 .2, EDGE .3, BR-A .4 |

203.0.113.0/24 and 198.51.100.0/24 are reserved for documentation (safe for a public repo).

## Router interfaces

| Router | Interface | Address | Role |
|---|---|---|---|
| HQ-GW1 | Gi0/0.10/.20/.30/.50/.99 | 10.1.10.2, 10.1.20.2, 10.1.30.2, 10.1.50.2, 10.1.99.2 (/24) | Gateway, HSRP VIP .1 |
| HQ-GW1 | Gi0/1 | 10.255.0.1/29 | Transit LAN |
| HQ-GW1 | Gi0/2 | 10.255.1.1/30 | WAN primary |
| HQ-GW1 | Loopback0 | 10.255.255.1/32 | Router ID |
| HQ-GW2 | Gi0/0.10/.20/.30/.50/.99 | 10.1.10.3, 10.1.20.3, 10.1.30.3, 10.1.50.3, 10.1.99.3 (/24) | Gateway, HSRP VIP .1 |
| HQ-GW2 | Gi0/1 | 10.255.0.2/29 | Transit LAN |
| HQ-GW2 | Gi0/2 | 10.255.1.5/30 | WAN backup |
| HQ-GW2 | Loopback0 | 10.255.255.2/32 | Router ID |
| HQ-EDGE | Gi0/0 | 10.255.0.3/29 | Transit LAN (NAT inside) |
| HQ-EDGE | Gi0/1 | 203.0.113.2/29 | To ISP (NAT outside) |
| HQ-EDGE | Gi0/2 | 10.1.100.1/24 | DMZ (NAT inside) |
| HQ-EDGE | Loopback0 | 10.255.255.3/32 | Router ID |
| ISP-RTR | Gi0/0 | 203.0.113.1/29 | To EDGE |
| ISP-RTR | Gi0/1 | 198.51.100.1/24 | To INET-HOST |
| BR-A-RTR | Gi0/0.10/.30/.50/.99 | 10.2.10.1/25, 10.2.10.129/26, 10.2.10.225/27, 10.2.10.193/27 | Branch gateways |
| BR-A-RTR | Gi0/1 | 10.255.1.2/30 | WAN to GW1 |
| BR-A-RTR | Gi0/2 | 10.255.1.6/30 | WAN to GW2 |
| BR-A-RTR | Loopback0 | 10.255.255.4/32 | Router ID |

## End devices

| Device | Address | Gateway | Method |
|---|---|---|---|
| USER-PC1, USER-PC2 | 10.1.10.x/24 | 10.1.10.1 | DHCP |
| PAY-TERM1 | 10.1.30.x/24 (.100-.199) | 10.1.30.1 | DHCP |
| DHCP-DNS-SRV | 10.1.20.10/24 | 10.1.20.1 | Static |
| APP-SRV | 10.1.20.20/24 | 10.1.20.1 | Static |
| PAY-SRV | 10.1.30.10/24 | 10.1.30.1 | Static |
| MGMT-SRV | 10.1.99.10/24 | 10.1.99.1 | Static |
| ADMIN-PC | 10.1.99.20/24 | 10.1.99.1 | Static |
| DMZ-WEB | 10.1.100.10/24 | 10.1.100.1 | Static |
| INET-HOST | 198.51.100.10/24 | 198.51.100.1 | Static |
| Branch PCs | 10.2.10.x (per VLAN) | Per VLAN | DHCP from BR-A-RTR |

## Branch VLSM worksheet (fill in by hand)

Show the subnetting for 10.2.10.0/24 here: block sizes, network and broadcast addresses, first and last usable host.
