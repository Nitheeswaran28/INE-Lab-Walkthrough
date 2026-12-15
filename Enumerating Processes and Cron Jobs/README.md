# Enumerating Processes and Cron Jobs

## 1. Lab Overview

Review the running processes on a Linux lab host and inspect cron configuration on the Kali workstation.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The lab provides a Kali desktop and a Linux host at `demo.ine.local`. The supplied solution reports **vsftpd 2.3.4** on TCP port **21**.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Record FTP service] --> B[Review host process inventory]
    B --> C[Locate the vsftpd PID]
    C --> D[Inspect Kali cron paths]
```

## 4. Tools Used

- **Nmap** reported the FTP port and service version.
- **Metasploit** provided the process inventory described in the solution.
- **ls** listed cron-related files and directories on Kali.

## 5. Task-by-Task Walkthrough

### T1. Record the FTP service

Use the service result to identify the FTP daemon and its port. Record where the scan was run and label the version as a banner observation.

![INE lab environment and tools](images/lab-tasks.png)

From Kali, the solution uses Nmap service detection against the assigned lab host.

```bash
nmap -sV demo.ine.local
```

The scan reports FTP on TCP 21 with the version label `vsftpd 2.3.4`. The solution describes a backdoor in the lab scenario. The version label alone does not establish whether another installation contains the backdoor.

### T2. Review running processes

On the authorized Linux console, compare process name, user, PID, and parent PID. Use process start time when matching a process across multiple snapshots.

The supplied process listing shows running processes and their process IDs (PIDs). Find `vsftpd` by name and record the PID shown in your session. The notes do not give a fixed PID.

### T3. Inspect cron-related paths on Kali

Record the host before listing cron directories. The note's directory listing came from Kali, so it documents the analyst machine. Compare scheduled jobs against execution logs before claiming they ran.

The solution reports that the Linux target lacked `crontab`, so it demonstrates a directory listing on **Kali**.

```bash
ls -al /etc/cron*
```

Review the visible files and directories. This lists cron-related paths on Kali. It does not inventory the target's scheduled jobs or show when a job last ran.

### Keep process evidence tied to the host

1. Record the hostname before saving process output. Compare the process name, user, PID, parent PID, and start time because PIDs can change after restart.
2. A process listing shows what is running at collection time. A cron directory or crontab shows what is scheduled, whether or not a job has run.
3. The source checked cron directories on Kali. Label those results as Kali observations and use Linux target records if assessing the target's scheduled jobs.

## 6. Key Concepts

- A **PID** identifies a process instance and can change when a service restarts.
- **Cron configuration** describes scheduled activity. Logs or process records help verify execution.

## 7. SOC / Real-World Relevance

Record the hostname and collection time with any process or scheduled-job finding. This helps another analyst distinguish evidence collected on the target from files inspected on the analyst workstation.

## 8. Quick Reference

| Goal | Evidence |
| --- | --- |
| Identify FTP exposure | TCP 21 and reported service version |
| Locate the service process | `vsftpd` name and PID |
| Review scheduling configuration | Kali's `/etc/cron*` paths |

## 9. Common Mistakes & Troubleshooting

- **The PID differs.** Use the current process listing.
- **The target lacks `crontab`.** Label the Kali example with its source host before recording any findings.

## 10. Conclusion

The lab links a reported FTP service to a running process.

The Kali example shows where to begin reviewing system cron configuration.

Recording the source host keeps the process and cron evidence in context.

[Source notes](lab-source.md)
