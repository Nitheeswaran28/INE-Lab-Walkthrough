# Maintaining Access I

## 1. Lab Overview

Investigate why SSH access continued after an account password changed. Use the lab outcome to understand what responders need to revoke and verify.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The lab provides a Kali desktop and an SSH server at `demo.ine.local`. The supplied notes refer to the lab account as `student`.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Identify SSH exposure] --> B[Review password change]
    B --> C[Compare authentication methods]
    C --> D[Review key revocation]
```

## 4. Tools Used

- **Nmap** reported the open SSH service.
- **SSH client** supplied the authentication observations described in the notes.

## 5. Task-by-Task Walkthrough

### T1. Record the SSH service

The notes report that the host was reachable and that the scan identified an open SSH service. Record the host, account, and time window for correlation with authentication logs.

The recording first inventories the client addresses, then shows a regular interactive SSH login before the connection interruption. Record the client address and account so the later events can be compared with the same baseline.

![Kali interface output at 00:15](images/video-client-addresses-0015.png)

### T2. Compare the two access events

The solution reports that a password change and SSH restart terminated the existing session. A later login using public-key authentication succeeded for the same account. Check authentication logs for the method, account, timestamp, source address, and key fingerprint where available.

The recording shows the remote host closing the SSH connection at **00:55**.

![SSH connection closed by remote host at 00:55](images/video-ssh-disconnect-0055.png)

### T3. Scope the credential exposure

Review the account's approved SSH keys and compare observed fingerprints with that inventory. If a private key may have been copied, coordinate revocation of the corresponding public key and check other systems that trust it. Verify that the revoked key is rejected, then review existing sessions separately.

### Compare authentication before and after rotation

1. Build a timeline of the password sign-in, SSH restart, and later key-based sign-in. In server logs, record the authentication method alongside the username and source.
2. Password changes and SSH key authorization are independent controls. Review the authorized key inventory and matching public fingerprints when validating access revocation.
3. When confirming containment, check both password policy and key authorization from an approved administrative session. Keep private-key material out of the evidence summary.

## 6. Key Concepts

- SSH passwords and public keys are separate authentication methods.
- Changing a password does not automatically revoke an authorized key.
- A key fingerprint helps compare authentication events with an approved key inventory.

## 7. SOC / Real-World Relevance

Build a timeline around the password change and subsequent login. Use it to check whether corrective actions covered all authentication methods in use.

## 8. Quick Reference

| Evidence | What to review |
| --- | --- |
| Password change | Account and timestamp |
| Subsequent SSH login | Method, source, and key fingerprint if logged |
| Key revocation | Authorized key inventory and verification result |

## 9. Common Mistakes & Troubleshooting

- **A login succeeds after reset.** Check which authentication method the server accepted.
- **The fingerprint is missing.** Check logging coverage and the authorized key inventory before assigning a key to the event.

## 10. Conclusion

The lab reports that SSH key authentication remained available after a password change.
An effective response reviews both the account password and authorized keys.
Authentication logs help verify the outcome.

[Source notes](lab-source.md)
