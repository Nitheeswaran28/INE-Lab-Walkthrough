# Editing Gone Wrong

## 1. Lab Overview

Audit a Linux account's delegated privileges. The lab contrasts a setuid inventory with a sudo policy check that revealed an unsafe rule.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The lab provides Firefox on Kali and a browser terminal at `target.ine.local:8000`. The terminal starts under the `student` account.

![INE lab tasks](images/lab-tasks.png)

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Review setuid inventory] --> B[List sudo permissions]
    B --> C[Document the unsafe delegation]
```

## 4. Tools Used

Firefox opens the terminal. `find` inventories root-owned setuid entries, and `sudo -l` lists permissions for the current account.

## 5. Task-by-Task Walkthrough

### T1. Review root-owned setuid entries

```bash
find / -user root -perm -4000 -exec ls -ldb {} \;
```

Compare the output with the host baseline. The supplied notes report no anomaly in this inventory.

The initial inventory includes familiar account-management binaries and sudo. Record the owner and mode of any unfamiliar program, then compare it with the package baseline. The recording moves to sudo policy because the inventory did not identify the lab's finding.

![Root-owned setuid inventory at 00:15](images/video-setuid-inventory-0015.png)

### T2. Inspect the sudo policy

```bash
sudo -l
```

At **00:27**, the recording shows that `student` could run `/usr/bin/man` as root without a password. Record the allowed executable, run-as user, and password requirement.

![Sudo policy output at 00:27](images/video-sudo-policy-0027.png)

### T3. Assess the delegation

The supplied solution reports that the rule allowed escalation to root. When auditing a real host, review how the rule was introduced, compare it with approved delegations, and check sudo and process logs for prior use.

### Review what sudo actually delegates

1. Start with the RunAs identity and the exact command and argument constraints shown by sudo -l. Record any NOPASSWD tag separately from command scope.
2. Check whether the permitted program starts an interactive pager. Its behavior under sudo is part of the privilege grant and needs review alongside the sudo rule.
3. After hardening the delegation, verify the intended administrative task still works and the standard account no longer receives the broad interactive grant.

## 6. Key Concepts

- **Setuid** and **sudo** are separate ways privileges can be delegated.
- **NOPASSWD** changes whether sudo prompts for a password. The allowed executable and run-as identity determine what the rule grants.
- An interactive program can offer capabilities beyond its primary purpose.

## 7. SOC / Real-World Relevance

Record the affected account and rule, review prior use, and coordinate correction with the policy owner.

## 8. Quick Reference

| Check | Reported finding |
| --- | --- |
| Root-owned setuid inventory | No anomaly reported |
| Sudo listing | Passwordless root access to `/usr/bin/man` for `student` |

## 9. Common Mistakes & Troubleshooting

- **The setuid review looks routine.** Check sudo delegation separately.
- **A rule looks narrow.** Review the allowed program's interactive capabilities before approving the delegation.

## 10. Conclusion

The sudo listing revealed a risky privilege delegation.
The identified rule provides a concrete lead for configuration and log review.

[Source notes](lab-source.md)
