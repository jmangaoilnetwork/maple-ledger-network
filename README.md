# Maple Ledger Financial: Enterprise Network Build

A multi-module network design and build for a **fictional** regional bank, done in **Cisco Packet Tracer** as a CCNA-level learning project. Each module adds one layer to the same network: Layer 2, gateways and HSRP, OSPF and a branch, NAT and a DMZ, security policy, management hardening, wireless and IPv6, Python config-as-code, and failover testing.

> Learning project only. It is inspired by payment-card segmentation ideas but is **not** a compliance assessment. All names, companies and addresses are fictional or from documentation ranges.

## Scenario

Headquarters campus, one branch office, a DMZ with a public web server, and an Internet edge. Payment systems are separated from everything else, guests never reach internal systems, and every device is managed securely.

## Platform

- Cisco Packet Tracer, version: **TBD** (fill in)
- Features Packet Tracer could not run are listed in [`docs/limitations.md`](docs/limitations.md), with the production design I would use instead.

## Status

| Module | Tag | What it adds | Status |
|---|---|---|---|
| M0 | `m0-design` | Design, addressing plan, repo structure | In progress |
| M1 | `m1-layer2` | VLANs, trunks, LACP, Rapid PVST+ | Not started |
| M2 | `m2-gateways` | Gateway routers, HSRP, DHCP, NTP | Not started |
| M3 | `m3-routing` | OSPF, branch, WAN failover, VLSM | Not started |
| M4 | `m4-edge` | NAT/PAT, DMZ, ISP | Not started |
| M5 | `m5-security` | ACL policy, port security | Not started |
| M6 | `m6-mgmt` | SSH, syslog, SNMP, backups | Not started |
| M7 | `m7-wireless-ipv6` | Access points, IPv6 | Not started |
| M8 | `m8-automation` | Python config-as-code | Not started |
| M9 | `v1.0` | Failure tests, write-up | Not started |

## Repository layout

| Path | Contents |
|---|---|
| `00-design/` | Topology diagram, device list, addressing, cabling, security policy, conventions |
| `configs/` | One sanitized config file per device |
| `packet-tracer/` | The `.pkt` file saved at the end of each module |
| `tests/` | Test matrix and failure test results |
| `automation/` | Python scripts, templates, inventory example |
| `docs/` | Limitations, smoke test log, troubleshooting log, design summary |

## How to read this repo

Each module has a Git tag. Check out a tag (for example `m3-routing`) to see the network exactly as it stood after that module.
