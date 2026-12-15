# Network Pivoting (Linux Web Server)

## 1. Lab Overview

Trace the reported compromise of a Linux web application and the resulting exposure of a MySQL server on a second network.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The lab provides a Kali desktop and a web host at `demo.ine.local`. The solution describes a separate MySQL server reached through the web host.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Identify web services] --> B[Review web process and configuration exposure]
    B --> C[Correlate connections to MySQL]
    C --> D[Assess database and host impact]
```

## 4. Tools Used

The supplied solution used Nmap for service inventory, curl for web application identification, and a MySQL client to inspect the database. It also used Metasploit during the simulation.

## 5. Task-by-Task Walkthrough

### T1. Identify exposed services

Inventory the public-facing service from the lab client and record the time and network boundary. This is the baseline for later host-to-host traffic.

![INE lab environment and tools](images/lab-tasks.png)

The solution reports **Apache 2.4.18** on TCP **80**, serving **CMS Made Simple 2.2.9.1**. It also reports a Finger service on TCP **79** that exposed account information. Verify the recorded software versions against the installed packages and review why each service was reachable.

### T2. Review the web host's access

Compare incoming web requests with processes running under the web service account. Track the earliest unexpected process or outbound connection when telemetry exists.

The notes report application compromise in the `www-data` context. The application configuration, `config.php`, exposed database credentials. The host had two network adapters on different subnets. Review the web service account's access to configuration files and compare its permitted network connections with the observed traffic.

### T3. Correlate database and host activity

Match database connection times, source addresses, and accounts with the web-host timeline. Record whether the data shows a successful login or only a connection attempt.

The second host exposed MySQL on TCP **3306**. The solution reports database access followed by command execution associated with a MySQL user-defined function. Review database authentication and administrative statements alongside file creation and process activity on the database host.

### Correlate web, database, and endpoint evidence

1. Record the inbound web transaction and the web process identity. Then identify outgoing database connections from the same host in the relevant time window.
2. Check the database authentication source and selected account against the application baseline. An application database login is routine unless other evidence ties it to unexpected activity.
3. Where network and host clocks differ, record offsets and source timestamps before constructing a sequence. Preserve enough context to distinguish observed access from inferred lateral movement.

## 6. Key Concepts

- **Service fingerprints** help identify software for follow-up.
- **Pivoting** uses an intermediate system to reach another network or service.
- Access to application configuration can expose credentials for a separate system.

## 7. SOC / Real-World Relevance

Correlate web requests, web worker activity, and database connections in time order. Review the app account's database permissions and network access to understand the scope of exposure.

## 8. Quick Reference

| Observation | Evidence to review |
| --- | --- |
| Apache and CMS | HTTP requests, application inventory, process records |
| Finger | Listener configuration and account information exposure |
| MySQL | TCP 3306 connections, authentication, and administrative activity |

## 9. Common Mistakes & Troubleshooting

- **A banner reports a version.** Verify the installed build and patch status.
- **A database connection uses the web host's address.** Compare its timing with web process activity.
- **Database access is confirmed.** Check host telemetry separately to establish operating system impact.

## 10. Conclusion

The lab links web application compromise to database exposure across a network boundary.

The reported database activity provides a lead for reviewing host-level impact.

[Source notes](lab-source.md)
