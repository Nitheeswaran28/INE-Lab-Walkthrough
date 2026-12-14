# Lab source notes

Condensed from the supplied solution. Credentials and operational guessing, exploitation, credential extraction, and forwarding procedures were omitted.

- The first host reported OpenSSH 7.7 and a MySQL 5.5.20-log listener bound to loopback on TCP 3306.
- The solution reported weak MySQL authentication and subsequent SYSTEM-level activity on the first host.
- The solution reported an active RDP client on the first host and a subsequent RDP logon to the second host.
