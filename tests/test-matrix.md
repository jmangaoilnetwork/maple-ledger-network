# Test matrix (M5)

Fill in at least 15 cases. Record the evidence (command output or screenshot name) for each.

| # | Source | Destination | Protocol / port | Expected | Actual | Pass | Evidence |
|---|---|---|---|---|---|---|---|
| 1 | USER-PC1 | APP-SRV | TCP 80 | Permit | | | |
| 2 | USER-PC1 | PAY-SRV | TCP 443 | Deny | | | |
| 3 | PAY-TERM1 | PAY-SRV | TCP 443 | Permit | | | |
| 4 | PAY-TERM1 | PAY-SRV | TCP 80 | Deny | | | |
| 5 | PAY-TERM1 | INET-HOST | ICMP | Deny | | | |
| 6 | | | | | | | |
