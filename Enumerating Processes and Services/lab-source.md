# Lab source notes

Condensed from the supplied solution. Exploitation and session migration instructions were omitted.

- The Windows host was reachable at `demo.ine.local`. Service inventory reported Rejetto HTTP File Server 2.3 on TCP port 80.
- The process inventory showed process names, PIDs, users, and program paths. The lab used `explorer.exe` as an example of locating a process by name.
- The solution used `net start` to list started services, `wmic service list brief` for service details, and `tasklist /SVC` to associate processes with services.
- The solution used `schtasks /query /fo LIST` to view configured scheduled tasks.
