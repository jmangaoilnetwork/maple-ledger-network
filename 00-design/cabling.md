# Cable map

Port names assume 2911 routers and 2960-24TT switches. Rename if your models differ.

| # | From | To | Cable | Purpose / mode |
|---|---|---|---|---|
| 1 | HQ-DS1 Gi1/0/2 | HQ-ACC1 Gi0/1 | Cross-over | Trunk |
| 2 | HQ-DS1 Gi1/0/3 | HQ-ACC2 Gi0/1 | Cross-over | Trunk |
| 3 | HQ-DS2 Gi1/0/2 | HQ-ACC1 Gi0/2 | Cross-over | Trunk |
| 4 | HQ-DS2 Gi1/0/3 | HQ-ACC2 Gi0/2 | Cross-over | Trunk |
| 5 | HQ-DS1 Fa0/23 | HQ-DS2 Fa0/23 | Cross-over | LACP EtherChannel 1 member |
| 6 | HQ-DS1 Fa0/24 | HQ-DS2 Fa0/24 | Cross-over | LACP EtherChannel 1 member |
| 7 | HQ-DS1 Gi1/0/1 | HQ-GW1 Gi0/0 | Straight-through | Trunk to GW1 |
| 8 | HQ-DS2 Gi1/0/1 | HQ-GW2 Gi0/0 | Straight-through | Trunk to GW2 |
| 9 | HQ-GW1 Gi0/1 | HQ-TRANSIT-SW Fa0/1 | Straight-through | Transit LAN (access VLAN 900) |
| 10 | HQ-GW2 Gi0/1 | HQ-TRANSIT-SW Fa0/2 | Straight-through | Transit LAN (access VLAN 900) |
| 11 | HQ-EDGE Gi0/0 | HQ-TRANSIT-SW Fa0/3 | Straight-through | Transit LAN (access VLAN 900) |
| 12 | HQ-GW1 Gi0/2 | BR-A-RTR Gi0/1 | Cross-over | Primary WAN |
| 13 | HQ-GW2 Gi0/2 | BR-A-RTR Gi0/2 | Cross-over | Backup WAN |
| 14 | HQ-EDGE Gi0/1 | ISP-RTR Gi0/0 | Cross-over | Internet uplink |
| 15 | ISP-RTR Gi0/1 | INET-HOST FastEthernet0 | Cross-over | Internet host |
| 16 | HQ-EDGE Gi0/2 | DMZ-WEB FastEthernet0 | Cross-over | DMZ |
| 17 | BR-A-RTR Gi0/0 | BR-A-SW Gi0/1 | Straight-through | Trunk |
| 18 | HQ-ACC1 Fa0/1 | USER-PC1 | Straight-through | Access VLAN 10 |
| 19 | HQ-ACC1 Fa0/2 | USER-PC2 | Straight-through | Access VLAN 10 |
| 20 | HQ-ACC1 Fa0/3 | PAY-TERM1 | Straight-through | Access VLAN 30 |
| 21 | HQ-ACC1 Fa0/4 | HQ-AP-CORP | Straight-through | Access VLAN 10 (M7) |
| 22 | HQ-ACC1 Fa0/5 | ADMIN-PC | Straight-through | Access VLAN 99 |
| 23 | HQ-ACC2 Fa0/1 | DHCP-DNS-SRV | Straight-through | Access VLAN 20 |
| 24 | HQ-ACC2 Fa0/2 | APP-SRV | Straight-through | Access VLAN 20 |
| 25 | HQ-ACC2 Fa0/3 | PAY-SRV | Straight-through | Access VLAN 30 |
| 26 | HQ-ACC2 Fa0/4 | MGMT-SRV | Straight-through | Access VLAN 99 |
| 27 | HQ-ACC2 Fa0/5 | HQ-AP-GUEST | Straight-through | Access VLAN 50 (M7) |
| 28 | BR-A-SW Fa0/1 | BR-USER-PC | Straight-through | Access VLAN 10 |
| 29 | BR-A-SW Fa0/2 | BR-PAY-TERM | Straight-through | Access VLAN 30 |
| 30 | BR-A-SW Fa0/3 | BR-GUEST-PC | Straight-through | Access VLAN 50 |

Wireless clients (M7) associate over the air and have no cable.
