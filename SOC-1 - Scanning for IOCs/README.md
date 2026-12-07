# SOC-1: Scanning for IOCs

## 1. Lab Overview

Investigate a Windows workstation after an endpoint alert and reports of slowness and unexpected pop-ups. Use LOKI to identify indicators of compromise (IOCs) and record the findings in TheHive.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

- **Windows workstation** with LOKI in the Desktop's `loki` folder.
- **Ubuntu machine** hosting TheHive at `http://localhost:9000`.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Run LOKI scan] --> B[Review file and process matches]
    B --> C[Record observables in TheHive]
    C --> D[Escalate to SOC Level 2]
```

## 4. Tools Used

- **PowerShell** to launch LOKI.
- **LOKI** to scan files and processes.
- **TheHive** to document and assign the case.

## 5. Task-by-Task Walkthrough

The findings come from the [redacted lab notes](lab-source.md).

### T1. Scan the workstation

On the Windows desktop, open PowerShell and run the supplied commands. The help command lists the available options. The scan checks all local hard drives.

```powershell
cd Desktop\loki
.\loki.exe --help
.\loki.exe --allhds
```

### T2. Review the file and process findings

Open the scan results in the LOKI folder. Record each path, rule match, timestamp, and available hash. The notes report the following observations from December 2, 2025.

| Observable | What the lab notes report |
| --- | --- |
| `C:\ProgramData\haha.exe` | Score 415 and a Mimikatz YARA match. MD5 `29efd64dd3c7fe1e2b022b7ad73a1ba5`. |
| `winfix.exe` in Administrator's Startup folder | Score 130 and a Metasploit-related YARA match. The lab notes report no result from the hash lookup. |
| `winfix.exe`, PID 4500 | LOKI ProcessScan reported a listener on `0.0.0.0:4444`. |
| `C:\Users\Public\89852140106261f4bda5e815876583e8` | YARA match for a suspected Windows SAM hive copy. |
| `C:\Windows\Disable.ps1` | Score 100. The notes associate MD5 `7d77408e1c6d11bf5623cd777444e8b8` with a script that may impair security controls. |

The Startup folder and listener together make `winfix.exe` a priority for review. A listener shows that the process was accepting connections. Review network records to establish whether anyone connected.

### T3. Document and escalate

In TheHive, create an empty case titled **Multiple Malicious Artifacts Detected via LOKI Indicating Post-Compromise Activity**. Set severity to **Critical** with **TLP:AMBER** and **PAP:AMBER** as specified in the lab. Add the file paths, hashes, and listener as observables with their sighting times.

Assign SOC Level 2 tasks to investigate the initial foothold and analyze the suspicious files. Transfer case ownership to SOC Level 2 for review.

## 6. Key Concepts

- **YARA matches** flag patterns found in a file. Use the matched rule and surrounding evidence to assess each alert.
- **Startup folder placement** supports T1547.001 as a persistence hypothesis.
- **A suspected SAM hive copy** supports investigating T1003.002. Review host logs to establish how the copy was created.
- **PowerShell execution and defense impairment** remain investigation leads. Seek script execution and security-control change records.

## 7. SOC / Real-World Relevance

Preserve the scan log and include the rule, path, and timestamp in the case. This gives the next analyst a starting point for locating the artifacts and checking how they got there.

## 8. Quick Command Cheat Sheet

```powershell
.\loki.exe --help
.\loki.exe --allhds
```

## 9. Common Mistakes & Troubleshooting

- **LOKI executable missing.** Check that PowerShell is in the Desktop's `loki` folder.
- **A hash search returns no results.** Keep the finding and review the rule match, file location, and process activity.
- **A scanner score is the only evidence.** Compare the score with the underlying match and corroborating host records.

## 10. Conclusion

The LOKI scan identified suspicious executables, a listener, and a suspected SAM hive copy.

The Startup folder finding and the listener gave the investigation a clear lead.

TheHive captured the observables and follow-up tasks for SOC Level 2.
