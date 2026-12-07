# SNMP Recon: Basics II

## 1. Lab Overview

Use read-only SNMP queries to inventory installed software, identify the operating system, and find the agent's hostname and contact. Review why write access to an SNMP agent is sensitive.

![INE lab overview and questions](images/lab-overview.png)

## 2. Lab Environment

The lab provides a Kali terminal and a target agent on UDP 161 at `192.X.Y.3`. Use the addresses assigned to your instance. The gateway at `192.X.Y.1` is outside the exercise scope.

```bash
ip addr
```

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Confirm lab address] --> B[Read software inventory]
    B --> C[Read agent identity]
    C --> D[Compare report and flag values]
```

## 4. Tools Used

- **Nmap** provides the package and system-description checks described in the PDF.
- **snmpwalk** reads specific branches of the agent's management data.
- **snmpcheck** provides a consolidated inventory view in the lab.

## 5. Task-by-Task Walkthrough

### T1. Compare installed software views (Q1–Q2)

The PDF uses Nmap's `snmp-win32-software` script and the installed-software name OID `1.3.6.1.2.1.25.6.3.1.2`. Compare package names reported by both methods. An empty result can reflect the agent's configuration or access permissions.

### T2. Assess write access (Q3)

The lab illustrates that write permissions on a misconfigured agent can affect more than inventory settings, potentially allowing code execution. For defensive validation, inspect the agent's configured access rules and confirm whether monitoring clients can write to any management objects.

### T3. Read the system description, contact, and hostname (Q4–Q7)

The PDF uses Nmap's `snmp-sysdescr` for the system description and the following read-only queries. Set `SNMP_TARGET` to your lab agent address and `SNMP_READ_COMMUNITY` to the authorized read-only community before running them.

```bash
snmpwalk -v2c -c "$SNMP_READ_COMMUNITY" "$SNMP_TARGET" 1.3.6.1.2.1.1.1
snmpwalk -v2c -c "$SNMP_READ_COMMUNITY" "$SNMP_TARGET" 1.3.6.1.2.1.1.4
snmpwalk -v2c -c "$SNMP_READ_COMMUNITY" "$SNMP_TARGET" 1.3.6.1.2.1.1.5
```

| Field | Reported result |
| --- | --- |
| System description | Read this field for the kernel and operating system details in your instance |
| Contact email | `admin@pentesteracademylabs.xyz` |
| Hostname | `victim-1` |

The contact and hostname are the two flag answers reported in the PDF.

![INE contact and hostname flag prompts](images/lab-flags.png)

### T4. Review the consolidated inventory (Q8)

The PDF uses snmpcheck to collect a broader view. Compare its identity and inventory fields with the individual SNMP queries.

## 6. Key Concepts

- **OIDs** identify data exposed by the agent. The system description, contact, and name are distinct fields.
- **Read permissions** govern which objects a client can view. **Write permissions** govern which objects a client can change.

## 7. SOC / Real-World Relevance

Review which clients can reach UDP 161 and whether each needs write access. Use the inventory results to identify information exposed to monitoring clients and check permissions against the intended configuration.

## 8. Quick Reference

| Field | OID |
| --- | --- |
| Installed software names | `1.3.6.1.2.1.25.6.3.1.2` |
| System description | `1.3.6.1.2.1.1.1` |
| System contact | `1.3.6.1.2.1.1.4` |
| System name | `1.3.6.1.2.1.1.5` |

## 9. Common Mistakes & Troubleshooting

- **The agent times out.** Check the assigned target address and authorized read settings.
- **The contact and hostname differ.** Verify that you queried their separate OIDs.
- **Software inventory is empty.** Check whether the agent exposes that branch to your monitoring client.

## 10. Conclusion

The lab shows how SNMP exposes software and system identity to a monitoring client.

The reported flags come from the contact and hostname fields.

Reviewing write permissions helps identify management access that could affect the host.

[Source notes](lab-source.md)
