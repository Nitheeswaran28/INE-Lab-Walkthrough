# Windows: PrivescCheck

## 1. Lab Overview

Review how a Windows configuration audit found an exposed administrator credential in WinLogon settings.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

INE provides a Windows VM and a Kali VM. The source starts the configuration audit on Windows as the standard user `student`.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Confirm user context] --> B[Review the WinLogon finding]
    B --> C[Assess credential exposure]
    C --> D[Verify remediation]
```

## 4. Tools Used

- **PowerShell** checks the current account and supports configuration review.
- **PrivescCheck** supplied the WinLogon finding in the lab.

## 5. Task-by-Task Walkthrough

### T1. Confirm the account context

Record the user SID or account name before interpreting report output. State whether the audit ran with a standard or elevated token.

![INE lab tasks](images/lab-tasks.png)

Open PowerShell on the Windows lab VM and run `whoami`. The source identifies the starting account as `student`.

### T2. Review the audit finding

In the report, identify the WinLogon finding, affected account, and configuration location. Mask the secret in screenshots and notes.

In the PrivescCheck report, locate the WinLogon credential finding and record the affected host and account. The source reports that the audit exposed a credential for the local Administrator account while running as `student`. Treat the report as sensitive because it can contain credential values.

### T3. Assess impact and record the lab outcome

Record the source's administrator-access outcome and flag separately from the initial evidence. After cleanup, compare a fresh standard-user audit with the original result.

The supplied walkthrough confirms that the credential was usable for administrator access. It then reports the flag from the Administrator desktop.

**Flag** `2b070a650a92129c2462deae7707b0c5`

### Check the finding from the affected context

1. Record the account from whoami and the audit context before interpreting results. The risk depends on whether a standard user can access the stored credential.
2. When reviewing the report, capture the setting and account while masking the secret. Keep the raw output in restricted evidence storage if it must be retained.
3. After removing the stored value and rotating the credential, repeat the same standard-user audit. Compare the finding and review subsequent administrator logons for unexpected sources.

### Capture identity without exposing the secret

Use `whoami /user` to record the user SID and `whoami /groups` to check the group's presence and attributes. This makes the audit context reproducible on a host with similarly named accounts.

If the finding remains after the change, compare the exact configuration location and account named in both reports. Record whether the value remains present or whether the report refers to a different stored credential.

## 6. Key Concepts

WinLogon automatic sign-in settings can expose credentials when the configuration stores them in a readable form. A local administrator credential can turn access as a standard user into control of the host.

## 7. SOC / Real-World Relevance

Remove the exposed credential from the automatic sign-in configuration, rotate it, and review administrator sign-ins. If endpoint telemetry recorded suspicious activity, correlate Windows logon events with process creation and outbound connections involving `mshta.exe` or PowerShell. After remediation, repeat the configuration audit from the standard-user context to verify that the finding is gone.

## 8. Quick Reference

| Item | Source finding |
| --- | --- |
| Starting account | `student` |
| Exposed account | Local Administrator |
| Finding | WinLogon credential exposure |
| Verification | Repeat the audit after removing the stored credential and rotating it |

## 9. Common Mistakes & Troubleshooting

- Check the audit's execution context before deciding which account could read a finding.
- Record the affected account and configuration location in tickets. Store sensitive audit output in restricted evidence storage.

## 10. Conclusion

The lab illustrates how a credential stored for automatic sign-in can expose administrative access to a standard user.

[Source notes](lab-source.md)
