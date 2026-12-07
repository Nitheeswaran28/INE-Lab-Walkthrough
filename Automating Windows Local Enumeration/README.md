# Automating Windows Local Enumeration

## 1. Lab Overview

Review the host information collected by automated Windows enumeration. Use the results to understand the machine's access context, software, and patch inventory.

![INE lab overview and finished status](images/lab-overview.png)

## 2. Lab Environment

The INE lab provides a Kali desktop and a Windows host at `demo.ine.local`. The notes report WinRM on TCP `5985`.

![INE lab environment and tools](images/lab-tasks.png)

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Review lab service findings] --> B[Group host inventory by category]
    B --> C[Review the enumeration report]
    C --> D[Identify evidence for defenders]
```

## 4. Tools Used

The lab uses Nmap for service inventory, Metasploit for the reported host checks, and the PowerShell-based JAWS utility to produce a consolidated report.

## 5. Task-by-Task Walkthrough

### T1. Record the service finding

The lab notes report that the Windows endpoint responded and that the service check found WinRM on port 5985. Record the port as remote-management context.

### T2. Review the Windows inventory

| Category | Finding or report field |
| --- | --- |
| Privileges | Administrative context, current privileges, and UAC status |
| User sessions | Current and previous user names and their security identifiers (SIDs) |
| Virtualization | The notes identify Xen as the hypervisor |
| Applications | Installed program inventory |
| Domain | The notes report that the host was outside a Windows domain |
| Patches | Installed updates, hotfix IDs, and installation dates |

### T3. Review the consolidated report

The lab notes identify `JAWS-Enum.txt` as the output of the PowerShell enumeration. Review which inventory categories the report covers and compare them with the individual checks. The supplied notes describe the output without providing the report itself.

## 6. Key Concepts

- **WinRM** provides Windows remote management. A listening service establishes availability.
- **SIDs** identify Windows security principals and help distinguish accounts with similar names.
- **Hotfix IDs** provide references for comparing installed updates against an expected baseline.

## 7. SOC / Real-World Relevance

Compare remote-management and PowerShell activity with approved administrative activity. Review the account, source host, time, and process records together when investigating an unusual inventory run.

## 8. Quick Reference

| Evidence | What to record |
| --- | --- |
| Service inventory | Host, service, and port |
| Account inventory | Names, SIDs, and privilege context |
| Software inventory | Applications and hotfix IDs |
| Consolidated report | Filename and categories covered |

## 9. Common Mistakes & Troubleshooting

- **User entries look duplicated.** Compare their SIDs and distinguish current sessions from previously recorded users.
- **A patch field is empty.** Check what the inventory collected before drawing conclusions.
- **WinRM is reachable.** Record service exposure separately from evidence about authentication or session activity.

## 10. Conclusion

The lab shows how automated inventory groups Windows host details for review.

The reported findings identify WinRM, Xen virtualization, and a host outside a Windows domain.

The inventory gives defenders context for reviewing remote management and host activity.

[Source notes](lab-source.md)
