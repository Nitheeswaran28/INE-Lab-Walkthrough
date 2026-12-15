# Maintaining Access: RDP

## 1. Lab Overview

Trace the reported compromise of a Windows web service and the subsequent changes that enabled Remote Desktop access.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The lab provides a Kali desktop and a Windows host at `demo.ine.local`. The supplied solution identifies BadBlue 2.7 on TCP port 80.

![INE lab environment and tools](images/lab-tasks.png)

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Record web service exposure] --> B[Review RDP and account changes]
    B --> C[Verify remote logon evidence]
```

## 4. Tools Used

Nmap supplied the service fingerprint. Metasploit was used in the simulation. FreeRDP displayed the resulting Windows desktop session.

## 5. Task-by-Task Walkthrough

### T1. Record the exposed service

The solution reports a reachable Windows host with BadBlue 2.7 on TCP 80, followed by access under an administrator account. Review web requests and endpoint process records to verify the initial activity.

The initial scan lists TCP 80, 135, 139, and 445. TCP 3389 is absent from this output. Compare that baseline with the later desktop evidence and corroborate any change with RDP configuration and logon records.

![Initial port inventory at 00:35](images/video-initial-listeners-0035.png)

### T2. Review changes to remote access

The notes report that RDP was enabled and a new account, `alice`, was added to **Remote Desktop Users** and **Administrators**. They also report that the account was hidden from the Windows sign-in screen. Compare local account creation, group membership, and Remote Desktop settings with the approved baseline.

### T3. Verify the remote session

The solution reports a successful RDP logon as `alice`. The recording shows the Windows desktop in the remote session at **02:55**. The material does not demonstrate a post-reboot logon.

![Windows desktop in the recorded RDP session at 02:55](images/video-rdp-desktop-0255.png)

### Distinguish account creation from remote use

1. Correlate account creation and local group membership changes with the time RDP became reachable. Record each change separately because enabling RDP alone does not identify who used it.
2. Review remote interactive logon evidence for account, source address, and time. Then compare against RDP session records where available.
3. After containment, verify the unexpected account and group membership are absent and confirm that the approved RDP configuration still matches the baseline.

## 6. Key Concepts

RDP configuration permits remote desktop connections. Account state and group membership affect who can sign in. An interactive desktop session establishes that access occurred at that time.

## 7. SOC / Real-World Relevance

Correlate changes to local accounts and groups with Remote Desktop logons. Check whether the user, source, and timing match approved administration.

## 8. Quick Reference

| Evidence | Reported finding |
| --- | --- |
| Web service | BadBlue 2.7 on TCP 80 |
| Local account | `alice` |
| Privilege changes | Remote Desktop Users and Administrators membership |
| Interactive session | Windows desktop at 02:55 |

## 9. Common Mistakes & Troubleshooting

- **RDP is enabled.** Review logon records to determine whether it was used.
- **The account is absent from the sign-in screen.** Check the local account and group inventory.
- **Persistence after reboot is assumed.** Verify that claim with later logon evidence.

## 10. Conclusion

The lab links an exposed web service to reported changes in Remote Desktop access.

Account and group records help explain who gained access.

The recording shows the resulting interactive session.

[Source notes](lab-source.md)
