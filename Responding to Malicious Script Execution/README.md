# Responding to Malicious Script Execution

## 1. Lab Overview

Investigate an alert for suspicious PowerShell activity on Windows. Use logon, process, and pipeline records to identify the account, remote execution service, and suspected script.

![INE lab overview and completion status](images/lab-overview.png)

## 2. Lab Environment

The lab provides a Windows GUI endpoint. The supplied notes identify a Kali machine as the source of the remote logon.

![INE investigation objective and tools](images/lab-tasks.png)

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Review Security logons] --> B[Trace WinRM process activity]
    B --> C[Review the LSASS thread event]
    C --> D[Correlate PowerShell pipeline records]
```

## 4. Tools Used

- **Event Viewer** opens the Security, Sysmon, and Windows PowerShell logs.
- **Sysmon** provides process creation and remote thread evidence.

## 5. Task-by-Task Walkthrough

### T1. Find the remote logon

In Event Viewer, open **Windows Logs → Security**. Identify the logon associated with `itstaff` and record the displayed source and time. The notes identify the source machine as Kali.

### T2. Identify the execution service

Open the **Sysmon Operational** log and inspect the Process Create event at **February 13, 2024, 10:57:04 AM**, as displayed in the lab. Compare the user, parent image, and command line. The notes report that `wsmprovhost.exe`, the WinRM provider host, launched the following command. This is evidence from the log.

```cmd
whoami /priv
```

The parent process and logon context link the activity to WinRM under `itstaff`.

### T3. Investigate the LSASS event

Review the Sysmon remote thread event. The notes identify `wsmprovhost.exe` as the source process and `lsass.exe` as the target. This is consistent with possible process injection and credential access. Investigate the associated PowerShell activity to identify the script.

### T4. Identify the suspected script

Open the **Windows PowerShell** log and filter for **Event ID 800**. Review pipeline details for `itstaff` near the Sysmon activity. The source notes associate the observed behavior with `Invoke-ReflectivePEInjection.ps1` and report that `Mimikatz.ps1` was loaded in memory through WinRM. The supplied evidence supports a suspected credential-access attempt. Whether credentials were extracted remains unverified.

## 6. Key Concepts

- **WinRM** provides Windows remote management. Process and logon records help establish the context of a remote command.
- **LSASS** handles authentication. An unexpected remote thread into it warrants investigation.
- **Event ID 800** provides PowerShell pipeline details that can help identify script activity.

## 7. SOC / Real-World Relevance

Preserve the logon, process, remote thread, and pipeline records together. Record the account, source machine, timestamps, and affected endpoint so another responder can check the sequence and investigate potential credential exposure.

## 8. Quick Reference

| Evidence | What to compare |
| --- | --- |
| Security logon | Account, source machine, timestamp |
| Sysmon Process Create | Parent image, user, command line |
| Sysmon remote thread | Source and target processes |
| PowerShell Event ID 800 | User context and pipeline details |

## 9. Common Mistakes & Troubleshooting

- **Multiple logons match.** Compare the source, account, and time window before linking them to a process.
- **PowerShell events are difficult to find.** Check the Windows PowerShell log and make sure the filter includes Event ID 800.
- **Only the thread event matches.** Use the pipeline records to check the script attribution.

## 10. Conclusion

The Security and Sysmon records linked remote activity under `itstaff` to WinRM.

The LSASS thread event and PowerShell pipeline details supported a suspected credential-access attempt.

The evidence gives responders a starting point for investigating the scope and impact.

[Source notes](lab-source.md)
