# Lab source notes

Condensed from the pasted solution. Exploitation, remote shell, and web shell transfer commands were omitted.

- The target at `demo.ine.local` was reachable, and Nmap reported Samba on TCP 445.
- The solution reports initial access through Samba and a later Wget download of `php-backdoor.php` from a Python HTTP server on Kali.
- The source reports a successful download.
