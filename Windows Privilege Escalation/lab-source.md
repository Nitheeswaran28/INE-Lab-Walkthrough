# Lab source notes

Condensed from the supplied solution. Exploit commands, payloads, and privilege escalation procedures were omitted.

- demo.ine.local exposed BadBlue 2.7. The solution reports UAC-related elevation followed by SYSTEM access.
- demo2.ine.local exposed HTTP File Server 2.3. The solution reports SYSTEM access associated with AppReadiness service permissions.
- The analysis machine showed missing DVTA DLL lookups. The solution reports administrator-context execution on the separate victim machine.
