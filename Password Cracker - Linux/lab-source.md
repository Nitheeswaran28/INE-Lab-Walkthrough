# Lab source notes

Condensed from the pasted solution. Exploitation, hash extraction, and password-cracking commands and the password answer were omitted.

- The host at `demo.ine.local` was reachable. Nmap reported ProFTPD 1.3.3c on TCP 21.
- The solution reports a backdoored FTP installation, followed by collection of Linux account hashes.
- The reported audit recovered a weak password for the root account.
