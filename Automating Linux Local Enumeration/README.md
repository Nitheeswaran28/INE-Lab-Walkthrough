# Automating Linux Local Enumeration

## 1. Lab Overview

Review the configuration, network, and system information that automated inventory tools collect from a Linux host.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The lab provides a Kali desktop and a Linux host at `demo.ine.local`. The supplied notes report an HTTP service on TCP port 80.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Record exposed service] --> B[Review configuration and network inventory]
    B --> C[Review system and account inventory]
    C --> D[Compare with LinEnum output]
```

## 4. Tools Used

- **Nmap** supplied the service inventory.
- **Metasploit** produced the configuration, network, and system inventories described in the notes.
- **LinEnum** displayed a consolidated Linux inventory in the terminal.

## 5. Task-by-Task Walkthrough

### T1. Record the service finding

Start the inventory with the service name and port from the source. Capture the banner and client vantage point so it can be matched to the Linux host inventory later.

![INE lab environment and tools](images/lab-tasks.png)

The notes report that the host was reachable and that Nmap found a web server on port 80. They identify Shellshock as the weakness in the lab scenario. Record service exposure separately from evidence of what ran on the host.

### T2. Review the collected inventory

From an authorized console, record hostname, user identity, and visible listeners before comparing the module output. A different account may see a different set of processes or sockets.

| Category | Evidence reported in the notes |
| --- | --- |
| Configuration | A list of local configuration files for review |
| Networking | Host network information saved for offline analysis |
| System | Distribution name and release, kernel version, and user accounts |

The supplied notes describe the report fields without listing the actual distribution or kernel version.

### T3. Compare the LinEnum output

Compare the LinEnum headings against manual checks such as ps for processes and ss for sockets. Record which rows agree and which were unavailable due to permissions.

Compare the terminal output with the individual inventories. Group repeated observations by category and record any extra fields separately. Check whether a missing field reflects a permission limit or a difference in what each tool collected.

### Validate automated findings manually

1. Record the host, account, collection time, and scope before comparing inventories. An unprivileged collection can omit paths visible to an administrator.
2. Pick a reported process, listener, or writable directory and corroborate it with a read-only local check. For example, compare a listener with ss output and its owning process with ps.
3. Record missing tools and permission errors alongside the result. An empty collector section may reflect collection limits rather than absence of the configuration.

## 6. Key Concepts

- **Service inventory** describes what is visible over the network.
- **Local inventory** adds host details such as kernel version and local accounts.
- **Collection permissions** affect which files and settings an inventory can read.

## 7. SOC / Real-World Relevance

If inventory activity follows suspicious web requests, compare request times with process and audit records. Check the account and parent process before deciding whether the collection was expected.

## 8. Quick Reference

| Question | Evidence to review |
| --- | --- |
| What service was exposed? | HTTP on TCP 80 |
| What system was inventoried? | Distribution, kernel, and account fields |
| What did the tools collect? | Configuration and network reports alongside LinEnum output |

## 9. Common Mistakes & Troubleshooting

- **Reports show different details.** Compare the fields each tool collects and the permissions available to it.
- **A version is missing.** Verify it in the host inventory before assigning a version.

## 10. Conclusion

The lab groups Linux inventory into configuration, networking, and system information.

Comparing the reports helps identify overlap and missing evidence.

The inventory gives defenders context for investigating unexpected collection activity.

[Source notes](lab-source.md)
