# Transferring Files To Linux Targets

## 1. Lab Overview

Trace an HTTP download from a Kali web server to a Linux endpoint. Review how service, network, and file records can establish what happened.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The exercise provides a Kali desktop and a Linux host at `demo.ine.local`. The solution reports Samba on TCP 445 on the Linux host and a separate HTTP server on Kali.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Record the Samba service] --> B[Identify the HTTP download]
    B --> C[Correlate process, network, and file evidence]
```

## 4. Tools Used

- **Nmap** supplied the service inventory.
- **Metasploit** was used in the lab's initial-access simulation.
- **Python** hosted the HTTP service on Kali.
- **Wget** retrieved the file on the Linux host.

## 5. Task-by-Task Walkthrough

### T1. Record the Samba finding

Record the source's Samba observation on TCP 445 and the scanner's vantage point. Keep service exposure separate from the reported file transfer.

![INE lab environment and tools](images/lab-tasks.png)

The solution reports that the host was reachable and exposed Samba on TCP 445. Record the exposed service and check installed package details if you need to verify the reported vulnerability.

### T2. Trace the reported download

Use the HTTP server log and destination file metadata to correlate when the recorded transfer occurred. Match the client and request path before attributing the file.

The [source notes](lab-source.md) report that Wget on Linux retrieved `php-backdoor.php` from a Kali-hosted HTTP server. The request traveled from Linux to Kali. The file data traveled back in the HTTP response.

### T3. Identify evidence to verify

Compare the destination file timestamp and process activity. A file write supports transfer; an execution record would be needed to establish launch.

| Evidence | What to check |
| --- | --- |
| Process record | Wget's parent process, account, and timestamp |
| Network or HTTP record | Client, Kali server, destination port, and requested filename |
| File record | Name, location, creation time, and hash if available |
| Web server or endpoint log | Any later request for the PHP file or related execution |

The solution reports a successful download. It does not establish execution or placement in a web root.

### Trace file delivery with read-only evidence

1. Record the Samba listener and host role as initial context. Then build a separate timeline for the source HTTP server and destination Linux host.
2. Compare the HTTP request, destination file metadata, and process records. A successful transfer and a file execution require different evidence.
3. For a harmless reproduction of the transfer mechanics, use a text fixture and compare its SHA-256 digest before and after transfer in the authorized lab.

## 6. Key Concepts

- **TCP 445** identifies the Samba exposure in this scenario.
- **HTTP** carried the later file transfer. The connection direction helps distinguish the two events.
- **File creation** establishes that a file appeared. Execution requires separate evidence.

## 7. SOC / Real-World Relevance

Correlate service, process, network, and file records by host and time. This helps responders connect a suspicious download to earlier activity and assess whether the file was used later.

## 8. Quick Reference

| Question | Evidence |
| --- | --- |
| What service was exposed? | Samba on TCP 445 |
| What retrieved the file? | Wget on the Linux endpoint |
| What was transferred? | `php-backdoor.php` from a Kali HTTP server |

## 9. Common Mistakes & Troubleshooting

- **The transfer direction is unclear.** Identify the host that sent the HTTP request.
- **Only a filename matches.** Compare paths, timestamps, and hashes where available.

## 10. Conclusion

The lab connects an exposed Samba service to a reported HTTP file transfer.

Linking process and network records helps establish how the file reached Linux.

Further evidence is needed to determine whether the file was used.
