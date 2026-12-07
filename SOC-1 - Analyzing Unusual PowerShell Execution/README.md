# SOC-1: Analyzing Unusual PowerShell Execution

## 1. Lab Overview

Investigate suspicious PowerShell activity on a Syntrix workstation. Build a timeline in Kibana using Windows and Sysmon events, then document the case in TheHive for SOC Level 2.

![INE lab overview showing the activity is finished](images/lab-overview.png)

## 2. Lab Environment

| Component | Role |
| --- | --- |
| Ubuntu machine 1 | Kibana at `http://localhost:5601` |
| Ubuntu machine 2 | TheHive at `http://localhost:9000` |
| Kibana index pattern | `syntrix` |
| Investigation window | November 2025 |

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[PowerShell script blocks] --> B[Sysmon process creation]
    B --> C[Sysmon network connections]
    C --> D[TheHive case and observables]
    D --> E[SOC Level 2 review]
```

## 4. Tools Used

- **Kibana Discover** to search and sort lab events.
- **Windows PowerShell and Sysmon logs** to correlate scripts, processes, and network connections.
- **TheHive** to document and assign the case.

## 5. Task-by-Task Walkthrough

The timeline comes from the [redacted lab notes](lab-source.md). All times below are shown as recorded in Kibana on November 17, 2025.

### T1. Find the suspicious script blocks

In **Discover**, select `syntrix`, set the date range to November 2025, and sort results oldest first.

```kql
winlog.channel:"Microsoft-Windows-PowerShell/Operational" AND winlog.event_id:4104
```

| Time | Observation |
| --- | --- |
| 11:21:33.749 | A script block under `sarah` on `PC01` fetched and ran the remote script `haha.ps1`. |
| 11:21:33.991 | A follow-up script block showed an encoded PowerShell command and a hidden window. |
| 11:21:34.158 | A subsequent script block showed additional in-memory script retrieval from `10.0.0.11` on port 8080. |
| 11:21:34.301 | A heavily obfuscated script block warranted further analysis. |

### T2. Identify the parent process

```kql
winlog.channel:"Microsoft-Windows-Sysmon/Operational" AND winlog.event_id:1
```

At **11:21:33.293**, `explorer.exe` launched `powershell.exe` on `PC01` under `sarah`. The encoded command in the process event matched the initial script retrieval described in the script block event. The logs identify the account context. The reason the process launched remains open for review.

### T3. Check the network connections

```kql
winlog.channel:"Microsoft-Windows-Sysmon/Operational" AND winlog.event_id:3
```

At **11:21:35.229–11:21:36.264**, `powershell.exe` on `PC01` initiated TCP connections from `10.0.0.50` to `10.0.0.11` on ports **80, 8080, and 4444**. The common process, destination, and timing support the script staging hypothesis. The purpose of the port 4444 connection remains undetermined.

### T4. Document and escalate in TheHive

Create an empty case titled **Suspicious PowerShell Activity Triggering Remote Script Execution**. Set severity to **High**, with **TLP:AMBER** and **PAP:AMBER** as specified in the lab. Attach the event timestamps and relevant records.

| Observable | Value | Role |
| --- | --- | --- |
| Destination IP | `10.0.0.11` | Suspected script host |
| Workstation | `PC01` / `10.0.0.50` | Affected asset |
| Account | `sarah` | Observed execution context |
| Script | `haha.ps1` | Initial script retrieved |
| Destination ports | `80`, `8080`, `4444` | Network context |

Record the script and follow-on URLs from the event as observables. Assign SOC Level 2 tasks to review the host and account, and to analyze the retrieved scripts. Transfer case ownership to the SOC Level 2 analyst.

## 6. Key Concepts

- **PowerShell 4104** records script block text when script block logging captures it.
- **Sysmon 1 and 3** show process creation and network connections. Correlate them by host, time, and process GUID when available.
- The lab maps observed behavior to **T1059.001** (PowerShell) and **T1027** (obfuscation). It also lists **T1570** (Lateral Tool Transfer) as a possible mapping for the internal script transfers.

## 7. SOC / Real-World Relevance

An incident handoff should link the script text to its parent process and outbound connections. This gives the next analyst a timeline for investigating account misuse and the role of the destination host.

## 8. Quick Command Cheat Sheet

Run each line separately in Kibana Discover.

```kql
winlog.channel:"Microsoft-Windows-PowerShell/Operational" AND winlog.event_id:4104
winlog.channel:"Microsoft-Windows-Sysmon/Operational" AND winlog.event_id:1
winlog.channel:"Microsoft-Windows-Sysmon/Operational" AND winlog.event_id:3
```

## 9. Common Mistakes & Troubleshooting

- **No results.** Check that the selected index pattern is `syntrix` and the date range includes November 17, 2025.
- **Timeline mismatch.** Verify Kibana's display time zone before entering sighting times in TheHive.
- **Multiple PowerShell processes.** Compare the host and process identifiers before attributing a connection to the suspicious script.

## 10. Conclusion

I traced suspicious PowerShell execution across script, process, and network records.

I identified the affected workstation and suspected script host.

I documented the evidence and follow-up tasks for SOC Level 2.
