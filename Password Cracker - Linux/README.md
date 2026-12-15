# Password Cracker: Linux

## 1. Lab Overview

Review how compromise of an exposed FTP service can put Linux account credentials at risk. Trace the lab findings from service identification to the recovery of a weak root password.

![INE lab overview and root password flag prompt](images/lab-overview.png)

## 2. Lab Environment

The lab provides a Kali desktop and a Linux host at `demo.ine.local`. The supplied solution reports **ProFTPD 1.3.3c** on **TCP 21**.

![INE lab environment and tools](images/lab-tasks.png)

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Identify the FTP service] --> B[Review the reported compromise]
    B --> C[Assess root credential exposure]
```

## 4. Tools Used

- **Nmap** supplied the reported service and version information.
- **Metasploit** was used in the lab simulation.
- **PostgreSQL** supported the lab's Metasploit database.

## 5. Task-by-Task Walkthrough

### T1. Record the exposed FTP service

The supplied scan identified ProFTPD 1.3.3c on port 21. The solution reports that the lab installation was backdoored. In an investigation, record the host, port, and version, then verify the installed package and its provenance.

The supplied recording shows the FTP service result at **00:20**. The address in the frame belongs to the recorded lab instance.

![Nmap output from the recording showing ProFTPD 1.3.3c on TCP 21](images/video-ftp-service-0020.png)

The recording checks the Kali interface addresses before starting the FTP scan. Record the lab-facing interface and distinguish its client address from the server address shown in the subsequent service result.

![Kali interface inventory at 00:15](images/video-client-addresses-0015.png)

### T2. Review the reported credential exposure

The solution reports that the FTP compromise was followed by collection of Linux account hashes. Correlate FTP requests with any available process execution and file-access records to assess how far the activity reached.

### T3. Record the root account finding

The solution reports that the lab recovered a weak password for `root` from a collected hash. Record the affected account and the reported outcome. Keep credential material in restricted evidence storage if the investigation requires it.

### Explain the impact of the reported password finding

1. An exposed password hash can be attacked offline, so failed-login limits do not resolve exposure of the hash file itself.
2. Record the account and how the source reached the finding while masking the password and hash. Correlate the initial FTP exposure with root account activity using host logs.
3. Remediation must address both the compromised service and the affected credential. Verify the replacement service version and review privileged access after rotation.

## 6. Key Concepts

- A **service fingerprint** describes the software a scan observed. Package evidence can help verify the finding.
- A **password hash** is derived from a password. Hash exposure puts accounts with weak passwords at risk.
- The **root account** has system-wide privileges, making its exposure especially consequential.

## 7. SOC / Real-World Relevance

Use service and host logs to scope the compromise, review privileged logins, and coordinate remediation of the service and rotation of affected credentials.

## 8. Quick Reference

| Finding | Evidence to review |
| --- | --- |
| FTP exposure | ProFTPD on TCP 21 |
| Reported compromise | FTP activity, process records, and package provenance |
| Root credential exposure | Authentication history and incident evidence |

## 9. Common Mistakes & Troubleshooting

- **Only a version banner is available.** Verify the package source and compare it with host evidence.
- **Root exposure is reported.** Check authentication records for later use of the account.

## 10. Conclusion

The lab connects an exposed FTP service to reported Linux credential exposure.

The recovery of a weak root password illustrates the impact of exposing password hashes.

Service, process, and authentication records help responders scope the incident.

[Source notes](lab-source.md)
