# Permissions Matter!

## 1. Lab Overview

Investigate a Linux filesystem replica with incorrect permissions. The lab shows how a writable authentication file can turn an ordinary account into a privileged one.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The INE lab provides a Kali desktop and a browser terminal at host `target.ine.local`, port `8000`.

![INE lab environment](images/lab-tasks.png)

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Review writable paths] --> B[Verify shadow file metadata]
    B --> C[Assess impact and check the baseline]
```

## 4. Tools Used

Firefox opens the lab terminal. The Linux `find` and `ls` utilities inspect paths and permissions.

## 5. Task-by-Task Walkthrough

### T1. Review writable paths

The lab uses this read-only search to locate paths writable by users in the **other** permission class. It excludes symbolic links and can still return directories and special files.

```bash
find / -not -type l -perm -o+w
```

The discovery output interleaves paths under /proc, access errors, and the persistent path /etc/shadow. Separate traversal errors from matches, then inspect the mode and owner of /etc/shadow in the next step.

![Writable-path output at 00:15](images/video-writable-file-inventory-0015.png)

### T2. Verify the authentication file's permissions

```bash
ls -l /etc/shadow
```

At **00:44**, the recording shows `/etc/shadow` owned by `root:shadow` with mode `-rw-rw-rw-`. The final `rw-` means any local user who can reach the file can read and write it under those mode bits.

![Terminal output showing world-writable shadow file permissions at 00:44](images/video-shadow-mode-0044.png)

### T3. Assess impact

The supplied solution reports that the misconfiguration allowed the lab user to obtain root privileges. For defensive review, compare the file with a trusted baseline, check authentication and file-change records, and assess whether credential data or privileged accounts were altered.

### Validate effective access to the authentication file

1. Record the mode, owner, and group without printing password hashes. Check ACLs where available because the displayed mode may not fully explain a user's effective access.
2. Compare the recorded settings with the distribution baseline. Avoid assuming a universal mode across Linux variants.
3. After remediation, recheck access from the original unprivileged context and compare metadata or integrity records for changes made during the exposure window.

## 6. Key Concepts

- **Owner, group, and other** each have their own permission bits.
- **File ownership** and **write permissions** both matter. A root-owned file can still allow writes from other users.
- **File metadata** can verify the exposure without displaying credential records.

## 7. SOC / Real-World Relevance

After restoring or cloning a system, compare ownership and permissions on authentication files against the approved baseline. Investigate unexpected writes alongside privileged authentication events.

## 8. Quick Reference

| Evidence | Reported finding |
| --- | --- |
| File | `/etc/shadow` |
| Owner and group | `root:shadow` |
| Mode | `-rw-rw-rw-` |

## 9. Common Mistakes & Troubleshooting

- **The scan returns many paths.** Prioritize sensitive files and verify each result with its metadata.
- **The file is owned by root.** Inspect the group and other permission bits before assessing access.

## 10. Conclusion

The permissions check identified a world-writable authentication file.

The recorded mode explains how the misconfiguration exposed privileged access.

Baseline and audit records help determine the scope of the issue.

[Source notes](lab-source.md)
