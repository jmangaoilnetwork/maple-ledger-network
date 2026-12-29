# Conventions

## Naming
- Site prefix, role, number: `HQ-GW1`, `HQ-ACC2`, `BR-A-RTR`. Servers and PCs use the role: `PAY-SRV`, `USER-PC1`.
- VLAN names are upper case and match the plan: USERS, SERVERS, PAYMENT, GUEST, MGMT.

## Git
- One commit per working step; message format: `M2: add HSRP priorities for VLANs 20 and 50`.
- One tag per finished module: `m1-layer2`, `m2-gateways`, `m3-routing`, `m4-edge`, `m5-security`, `m6-mgmt`, `m7-wireless-ipv6`, `m8-automation`, and `v1.0` at the end.
- Save the Packet Tracer file as `packet-tracer/maple-ledger-<module>.pkt` at the end of each module.

## Configs
- Export each device config into `configs/<hostname>.cfg`.
- Replace every real password, key and community string with a placeholder such as `<PASSWORD>` before committing.

## Platform honesty
- Say which platform each module was built on.
- If a command is rejected, log it in `docs/limitations.md` instead of leaving it out.
