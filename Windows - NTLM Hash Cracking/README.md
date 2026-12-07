# Windows: NTLM Hash Cracking

## 1. Lab Overview

Review how a vulnerable Windows web service can lead to credential exposure. Follow the lab's reported findings from service identification to password recovery, then identify what responders would verify.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The INE lab provides a Kali desktop and a Windows server at `demo.ine.local`. The notes report **BadBlue 2.7** on TCP port **80**.

![INE lab environment and tools](images/lab-tasks.png)

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Record web service and version] --> B[Review credential exposure]
    B --> C[Record password audit outcome]
    C --> D[Identify response evidence]
```

## 4. Tools Used

- **Nmap** supplied the service and version information reported in the lab.
- **Metasploit** was used in the lab simulation. This walkthrough records the resulting findings.

## 5. Task-by-Task Walkthrough

The timeline comes from the [condensed source notes](lab-source.md).

### T1. Record the exposed service

The notes report that the Windows host was reachable and that the service inventory identified BadBlue 2.7 on port 80. In an investigation, record the endpoint, product, version, and port so the service owner can validate the exposure.

### T2. Review the reported credential exposure

After access through the web service, the lab reports activity involving `lsass.exe` and collection of Windows password hashes. For defensive review, correlate web requests with available endpoint process and credential-access telemetry. Check the source process, target process, account context, and timestamp.

### T3. Record the audit result

The supplied solution reports that weak passwords were recovered for the **Administrator** and **bob** lab accounts. Record the affected accounts and the outcome. Keep the password values and hashes in restricted evidence storage if required by the investigation.

## 6. Key Concepts

- **NT hashes** are password-derived values used by NTLM authentication. Exposure can put accounts with weak passwords at risk.
- **LSASS** is a Windows process involved in authentication. Unusual access to it is a lead for credential exposure review.
- **Service version evidence** helps identify what software was exposed. Web and endpoint records help establish whether it was abused.

## 7. SOC / Real-World Relevance

Scope affected accounts and check for subsequent authentication activity. Preserve web and endpoint logs, address the exposed service, and coordinate credential rotation for accounts assessed as compromised.

## 8. Quick Reference

| Evidence | What to record |
| --- | --- |
| Service inventory | BadBlue 2.7 on TCP 80 |
| Endpoint activity | `lsass.exe` and the associated process context |
| Password audit | Administrator and bob identified as affected |

## 9. Common Mistakes & Troubleshooting

- **The service version is unclear.** Compare the inventory result with the installed application record.
- **LSASS activity has several possible sources.** Correlate the source process and timestamp with related endpoint events.
- **Account impact is uncertain.** Review authentication records for subsequent use of the affected accounts.

## 10. Conclusion

The lab connects an exposed Windows web service with credential access.

The reported audit recovered weak passwords for two lab accounts.

The findings help prioritize service remediation and credential review.
