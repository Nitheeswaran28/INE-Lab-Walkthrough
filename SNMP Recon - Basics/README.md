# SNMP Recon: Basics

## 1. Lab Overview

Review what a Simple Network Management Protocol (SNMP) agent exposes to a monitoring client. Compare process and interface inventories and assess the permissions of the lab's configured community strings.

![INE lab overview and scope](images/lab-overview.png)

## 2. Lab Environment

The lab provides a Kali terminal at `192.X.Y.2` and an SNMP agent at `192.X.Y.3`. Use the subnet assigned to your instance. The gateway at `192.X.Y.1` is outside the exercise scope.

```bash
ip addr
```

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Confirm lab addressing] --> B[Identify SNMP agent port]
    B --> C[Compare process and interface inventory]
    C --> D[Review community permissions]
```

## 4. Tools Used

- **Nmap** supplied the lab's UDP, process, and interface observations.
- **snmpwalk** queried read-only management data.
- **Metasploit** supplied the community access results described in the lab notes.

## 5. Task-by-Task Walkthrough

The findings below come from the [condensed source notes](lab-source.md). The supplied screenshots show the lab objectives and flag prompts.

![INE task list](images/lab-tasks.png)

### T1. Identify the SNMP agent port

The answer for Q1 is **UDP 161**. This is the port the lab checks for agent queries. A UDP scan can be slow because a lack of response can trigger timeouts and retries.

### T2. Compare process inventories

For Q2 and Q3, both methods reported `sh`, `startup.sh`, `snmpd`, and `supervisord`. Compare the process path and parameter rows. The notes show `sh` receiving `-c /startup.sh` and Python acting as the interpreter for `supervisord`.

### T3. Review community permissions

For Q4 and Q5, the notes report that two default community strings were accepted. One provided **read-only** access and the other provided **read-write** access. Treat these as different levels of exposure when reviewing the agent configuration.

### T4. Compare interface inventories

For Q6 and Q7, the reported interfaces were `lo`, `ip_vti0`, and `eth0`. Compare the interface descriptions with the address table to see which entries have an IP address.

![INE flag prompts](images/lab-questions.png)

## 6. Key Concepts

- **Community strings** control access in this SNMPv2c lab. Read and write permissions expose different capabilities.
- **OIDs** identify managed data. A walk retrieves entries under a selected branch.
- **Process parameters** help explain what an interpreter or script runner is doing.

## 7. SOC / Real-World Relevance

Review which management clients can reach the agent and which permissions each client has. Unnecessary read access exposes host inventory. Unnecessary write access can allow changes to writable objects.

## 8. Quick Reference

| SNMP data | OID from the lab |
| --- | --- |
| Process paths | `1.3.6.1.2.1.25.4.2.1.4` |
| Process parameters | `1.3.6.1.2.1.25.4.2.1.5` |
| IPv4 address entries | `1.3.6.1.2.1.4.20.1` |
| Interface descriptions | `1.3.6.1.2.1.2.2.1.2` |

## 9. Common Mistakes & Troubleshooting

- **The agent does not respond.** Confirm the lab address and check the agent port and authorized read access.
- **The process lists look different.** Compare matching table indexes before associating a path with its parameters.
- **An interface has no address entry.** Review the interface table and address table as separate views.

## 10. Conclusion

The lab identifies the SNMP agent on UDP 161.

The two inventory methods agree on the reported processes and interfaces.

The community access findings illustrate the risk of default management permissions.
