# Failure test plan (M9)

| # | Action | Expected result | Measured | Pass |
|---|---|---|---|---|
| 1 | Power off HQ-GW1 | HSRP fails over; users keep Internet; DHCP still works | | |
| 2 | Shut the primary WAN link (GW1 to BR-A) | OSPF moves branch traffic to the backup link | | |
| 3 | Pull an access-switch uplink | STP reconverges; short gap only | | |
| 4 | Power off HQ-EDGE | Outage (single point of failure): document it and the fix | | |
| 5 | Rogue DHCP server on an access port | Snooping drops its offers (if supported); otherwise record the attack | | |
| 6 | Unknown PC on a secured port | Port-security violation logged or port err-disabled | | |
| 7 | User tries to reach PAY-SRV | Denied; ACL counter increments | | |
| 8 | Internet host tries internal addresses | Denied; only DMZ-WEB on 80/443 is reachable | | |
| 9 | Telnet to a device / SSH from a user PC | Refused | | |
| 10 | Make MGMT-SRV unreachable | Network keeps working; logging and backups fail visibly | | |
| 11 | Repeat tests 7 and 8 while GW2 is the active gateway | Still denied: both gateways enforce the same policy | | |
