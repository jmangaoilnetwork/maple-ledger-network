# Security policy (implemented in M5)

Applied identically on both HQ gateways (and on the branch router for branch traffic).

| # | From | To | Rule |
|---|---|---|---|
| 1 | Users | Servers | Permit DNS (53), HTTP/HTTPS (80/443) and the app port; deny the rest |
| 2 | Users, Guest | Payment | Deny all |
| 3 | Payment terminals (HQ and branch) | PAY-SRV | Permit TCP 443 only |
| 4 | Payment, Management | Internet | Deny (excluded from NAT and blocked by ACL) |
| 5 | Users, Servers | Internet | Permit through PAT; PAY-SRV never reaches the Internet |
| 6 | Guest | Internet only | Permit DNS to the DNS server; deny everything toward 10.0.0.0/8; permit the rest |
| 7 | Internet | DMZ-WEB (203.0.113.3) | Permit TCP 80/443 only; deny everything else inbound |
| 8 | DMZ | Internal (10.0.0.0/8) | Deny; allow Internet access as needed |
| 9 | Management | Devices | SSH and SNMP only from MGMT-SRV and ADMIN-PC; devices may send syslog (udp 514) to MGMT-SRV |
| 10 | Everything else | Everything else | Implicit deny; use `log` on the denies that matter |

## ACL gotchas to remember

- Inbound ACLs on a gateway subinterface also see DHCP broadcasts (permit udp 67/68) and HSRP hellos from the other gateway (udp 1985 to 224.0.0.2 for v1, 224.0.0.102 for v2).
- Inbound on the Internet-facing interface, traffic is checked against the public address (203.0.113.3), not the private one.
- Both gateways must carry identical ACLs, or failover changes the policy.
