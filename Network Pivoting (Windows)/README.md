# Network Pivoting (Windows)

## 1. Lab Overview

Trace how access to one Windows host exposed a loopback-only database and enabled later Remote Desktop access to a second host.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The lab provides Kali, `demo.ine.local`, and `demo2.ine.local`. The first host responded to the initial reachability check. The second did not.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Review initial SSH access] --> B[Identify local database exposure]
    B --> C[Assess privileged activity]
    C --> D[Correlate RDP logon on second host]
```

## 4. Tools Used

Nmap supplied the service fingerprints. The lab used SSH and FreeRDP for remote sessions and Metasploit and Hydra during the simulation.

## 5. Task-by-Task Walkthrough

### T1. Record the first connection

Record initial service reachability and the network location of the observer. The baseline should identify which connections were direct.

![INE lab environment](images/lab-tasks.png)

The solution reports **OpenSSH 7.7** on TCP **22** of `demo.ine.local`, followed by SSH access as `admin`. In a defensive review, record the account, source address, and authentication outcome.

### T2. Identify the local database

Use the first host inventory to distinguish a database listening locally from one reachable across the lab network. Correlate listening endpoints with the process owner in local telemetry.

The notes identify `mysqld` listening on loopback at TCP **3306**. It did not appear as an open port in the external scan. The lab subsequently identified **MySQL 5.5.20-log** through the existing SSH connection and reported weak database authentication followed by SYSTEM-level access. Correlate the SSH session, database authentication records, and endpoint process events.

### T3. Trace the second host's RDP session

Compare the second host's remote interactive logon, RDP session entries, and source address. Confirm the time ordering with the first host's network records.

The notes report an active `mstsc.exe` session under Administrator on the first host, exposure of credentials associated with the second host, and a successful RDP logon to `demo2.ine.local`. Compare the first host's outbound connections with the second host's logon records to assess whether the events belong to the same sequence.

### Reconstruct the RDP path from logs

1. Record what the initial client could reach directly and which activity originated from the first Windows host. Different network vantage points can explain different reachability results.
2. On the second Windows host, review the remote interactive logon and related RDP session records. Compare account, source address, and timestamp with the first host's activity.
3. A successful login confirms authentication. Use endpoint and network records to establish how the session arrived and whether that path crossed an intended boundary.

## 6. Key Concepts

- **Loopback binding** limits where a service accepts connections. Local processes and authorized intermediaries can still reach it.
- **Pivoting** uses an intermediate host to reach another system.
- An active RDP client is a lead. Connection and logon records provide stronger evidence of which account accessed which host.

## 7. SOC / Real-World Relevance

Review SSH, database, endpoint, and RDP evidence together. Record where each source saw the traffic, because a connection relayed through an intermediate host can appear to originate there.

## 8. Quick Reference

| Observation | Evidence to review |
| --- | --- |
| Initial SSH access | OpenSSH 7.7, TCP 22, account and source address |
| Local database | MySQL 5.5.20-log, loopback TCP 3306, authentication outcomes |
| Second host access | RDP connection and target-side logon records |

## 9. Common Mistakes & Troubleshooting

- **The scan misses a service.** Check its listening address and the scanner's network position.
- **The second host does not answer a ping.** Record the result for that probe and verify reachability with the relevant flow or firewall logs.
- **A client process is running.** Check target-side logon evidence before attributing a session.

## 10. Conclusion

The lab links SSH access to exposure of a local database and later RDP activity.

Correlating evidence across both hosts helps reconstruct the path and assess account exposure.

[Source notes](lab-source.md)
