# Windows Privilege Escalation

## 1. Lab Overview

Investigate three Windows privilege-boundary failures involving User Account Control (UAC), a Windows service, and DLL loading.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

Kali provides access to `demo.ine.local` and `demo2.ine.local`. The Windows Analysis-Machine and Victim-Machine are separate. The lab uses the analysis machine to observe DVTA behavior and reports the execution outcome on the victim.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Identify services and user context] --> B[Review UAC and service evidence]
    C[Inspect DVTA in Process Monitor] --> D[Review DLL lookup and directory permissions]
    B --> E[Record impact by host]
    D --> E
```

## 4. Tools Used

**Nmap** supplied service fingerprints. **Process Monitor** showed file lookups. The solution also used **PowerUp** to identify a service configuration issue and **Metasploit** in the simulation.

## 5. Task-by-Task Walkthrough

### T1. Compare group membership and process identity

Capture the user identity and group information for each Windows session separately. Inspect token context before attributing administrative privileges.

![INE lab environment and tasks](images/lab-tasks.png)

The notes report **BadBlue 2.7** on TCP 80 of `demo.ine.local`. The account `alice` belonged to Administrators, but the initial process did not have an elevated token. The solution reports later elevation involving `ComputerDefaults.exe` and a transition to SYSTEM. For triage, compare process ancestry, token elevation, and account context.

### T2. Review the privileged service

Review the privileged service account, executable path, and effective write permissions from the analysis view. Keep the affected host beside each item.

The notes report **HTTP File Server 2.3** on TCP 80 of `demo2.ine.local`. The account `alice` was outside Administrators on this host. The solution attributes the reported SYSTEM access to unsafe permissions on the **AppReadiness** service. Review the service security descriptor, service identity, and configuration change records.

### T3. Inspect the DVTA DLL lookup

Filter the analysis VM's Process Monitor view to the DVTA process and DLL lookup evidence. Check whether a missing candidate is in a location writable by the standard user and record the privileged process context.

In Process Monitor on the analysis machine, review `CreateFile` events for `dvta.exe` with the result `NAME NOT FOUND`. The notes report missing lookups for `Dwrite.dll` and `VERSION.dll` under `C:\dvta`. Check directory permissions and application startup context. A missing-file event is a lead. Use module-load telemetry to verify what the process actually loaded. The supplied solution reports administrator-context execution on the separate victim machine.

### Separate the three Windows findings

1. For account evidence, record the user, active token, and group membership independently. Group membership alone does not establish the privileges of an individual process.
2. For service evidence, compare the service account with the permissions on its configured executable and parent directories. Preserve the service configuration before correcting the ACL.
3. For DVTA, group Process Monitor events by process and candidate DLL path. A missing lookup is routine on its own. Review effective write access and whether the privileged application later loads a candidate.

## 6. Key Concepts

- Administrator group membership and the elevation state of a process are separate observations.
- Service permissions govern who can change a service. The service identity governs the privileges under which it runs.
- DLL lookup failures can identify unexpected search locations. Directory permissions and module-load evidence help establish impact.

## 7. SOC / Real-World Relevance

Keep evidence for each host separate. Correlate process records, service changes, and module loads before assigning a cause to the elevated activity.

## 8. Quick Reference

| Scenario | Evidence to review |
| --- | --- |
| UAC | Account membership, process token, and ancestry |
| AppReadiness | Service permissions, identity, and configuration changes |
| DVTA | Process Monitor results, directory permissions, and module loads |

## 9. Common Mistakes & Troubleshooting

- **An account is in Administrators.** Verify the specific process token.
- **A service runs as SYSTEM.** Verify which accounts can change its configuration.
- **Process Monitor shows a missing DLL.** Check whether the application later loaded a DLL and from which path.

## 10. Conclusion

The lab shows three ways Windows privilege boundaries can fail.

Process, service, and DLL records provide different evidence for each finding.

Keeping the hosts separate makes the investigation easier to verify.

[Source notes](lab-source.md)
