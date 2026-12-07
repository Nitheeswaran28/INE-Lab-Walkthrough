# Lab source notes

Condensed from the supplied solution. Backdoor activation, flag retrieval, and automated vulnerability-probing code were omitted.

- Four assigned hosts responded to ICMP discovery. The notes report that a port check with host discovery disabled found TCP 3389 open on the fifth, `demo3.ine.local`.
- The targeted port output distinguishes filtered results on `demo3.ine.local` from closed ports on other hosts.
- The notes report Linux on `demo.ine.local` and Windows Server 2012 R2 on `demo4.ine.local` as scan fingerprints.
- The source reports a ProFTPD backdoor finding on `demo2.ine.local` and an Ajenti 2.1.31 page marker on `demo.ine.local`.
- The Lua example inspects HTTP page content. The Python example organizes Nmap scan output.
