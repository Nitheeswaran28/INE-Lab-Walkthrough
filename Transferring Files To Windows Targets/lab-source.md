# Lab source notes

Condensed from the supplied solution. Exploitation, session access, and credential-tool transfer commands were omitted.

- The Windows host was reachable at demo.ine.local. The service inventory reported Rejetto HTTP File Server 2.3 on TCP port 80.
- The solution reports that a Python HTTP server on Kali hosted mimikatz.exe.
- Windows used Certutil to download the file from 10.10.31.3 to C:\Temp\mimikatz.exe. The supplied solution reports that the download succeeded.
