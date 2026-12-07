# Transferring Files To Windows Targets

## 1. Lab Overview

Trace a file transferred from a Kali-hosted web server to a Windows endpoint. Use the reported tool, network destination, and file path to identify evidence a responder could check.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The lab provides a Kali desktop and a Windows host at `demo.ine.local`. The source notes report Rejetto HTTP File Server 2.3 on TCP port 80 on the Windows host. The separate HTTP server used for the transfer ran on Kali.

![INE lab environment and tools](images/lab-tasks.png)

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Record Windows service exposure] --> B[Identify Kali HTTP source]
    B --> C[Correlate Windows process and connection]
    C --> D[Verify destination file]
```

## 4. Tools Used

- **Nmap** provided the service version reported in the lab.
- **Python HTTP server** hosted the file on Kali.
- **Certutil** was the Windows process used for the reported download.

## 5. Task-by-Task Walkthrough

### T1. Record the exposed service

The lab notes report that Windows was reachable and serving Rejetto HTTP File Server 2.3 on port 80. Record this as context for the initial access described in the [source notes](lab-source.md).

### T2. Trace the transfer

The notes report that a Python HTTP server on Kali hosted `mimikatz.exe` and that Windows used `certutil.exe` to download it. The expected direction is an outbound HTTP request from Windows to Kali, with the file data returned in the response.

### T3. Compare endpoint and network evidence

| Evidence to review | Reported detail |
| --- | --- |
| Process | `certutil.exe` |
| Network destination | `10.10.31.3`, TCP port `80` |
| File path | `C:\Temp\mimikatz.exe` |

Compare process creation, network connection, and file creation records around the same time if available. The supplied material reports a successful transfer. Execution of the downloaded file remains unverified.

## 6. Key Concepts

- **Service inventory** identifies software listening for connections. It supplies context for investigating how access began.
- **Download provenance** links a local file to the process and network source that brought it onto the host.
- **File creation and execution** are separate events. Use process records to verify execution.

## 7. SOC / Real-World Relevance

A built-in utility can appear in ordinary administration and suspicious activity. Check its parent process, account, destination, and resulting file before classifying the event.

## 8. Quick Reference

| Question | Evidence to review |
| --- | --- |
| Which process initiated the transfer? | Process creation records |
| Where did the request go? | Network connection or web server logs |
| Which file appeared on the endpoint? | File creation records |
| Did the file run? | Subsequent process creation records |

## 9. Common Mistakes & Troubleshooting

- **Both systems use port 80.** Compare host addresses and connection direction to distinguish the Windows service from the Kali HTTP server.
- **The file path is missing.** Check file creation records near the download time.
- **Only a filename matches.** Compare the path, timestamps, and any available file hash.

## 10. Conclusion

The lab reports an HTTP file transfer from Kali to Windows using Certutil.

Process, network, and file evidence can connect the download to its source.

The reported transfer gives responders a lead for checking whether the file was later executed.
