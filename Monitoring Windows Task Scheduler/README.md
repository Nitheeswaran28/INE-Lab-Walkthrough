# Monitoring Windows Task Scheduler

## 1. Lab Overview

Use Sysmon and Wazuh to detect new scheduled tasks and show their configured actions in the dashboard. Scheduled tasks are common in Windows administration and can also be used for persistence.

## 2. Lab Environment

| Machine | Role |
| --- | --- |
| Ubuntu 20.04 | Wazuh manager and dashboard at `https://localhost` |
| Windows Server 2019 | Monitored endpoint with the Wazuh agent and Sysmon |

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Sysmon registry event] --> B[Wazuh task creation alert]
    B --> C[Read task metadata on endpoint]
    C --> D[Forward structured task details]
    D --> E[Review enriched alert in dashboard]
```

## 4. Tools Used

- **Sysmon** records registry activity on the Windows endpoint.
- **Wazuh agent and manager** collect events, match rules, and display alerts.
- **PowerShell** starts the agent service and can read task metadata.

## 5. Task-by-Task Walkthrough

Use the [redacted lab notes](lab-source.md) for the original defensive configuration blocks.

### T1. Connect the Windows agent

On Ubuntu, identify the manager address with the lab command.

```bash
ip addr
```

Install the lab-provided agent MSI on Windows. Set both the manager and registration server to the Ubuntu address and assign the agent to the `default` group. Start the service, then verify the agent shows as active in Wazuh.

```powershell
Start-Service -Name WazuhSvc
```

### T2. Forward Sysmon events

Add a Windows `eventchannel` source for `Microsoft-Windows-Sysmon/Operational` in `/var/ossec/etc/shared/default/agent.conf`. Confirm that Sysmon events reach the manager.

### T3. Detect task creation

Add rule `115006` in `/var/ossec/etc/rules/local_rules.xml`. The lab rule matches a Windows event tagged `technique_id=T1053,technique_name=Scheduled Task` with event type `CreateKey`. Rule `115007` suppresses a specific UpdateOrchestrator registry path.

### T4. Plan the task metadata collector

The active response reads the task name and its configured actions and writes them as JSON to `logs\scheduled-tasks.log`. Keep alert input as data, use the task path and name to resolve the exact task, and keep the collector read-only.

### T5. Associate the response with the detection

The lab manager configuration in `/var/ossec/etc/ossec.conf` maps rule `115006` to the endpoint's metadata collector. Enable this mapping after the collector has been validated.

### T6. Forward the response log

Add `logs\scheduled-tasks.log` to the Windows agent configuration using the lab's `syslog` input format. Verify that an event from the log reaches the manager.

### T7. Display the task action

In `local_rules.xml`, the lab's JSON rules `115008` and `115009` display the task name and executable. The first includes arguments when present, and the second handles the lab's null argument case. Apply the manager changes using the supplied restart command.

```bash
systemctl restart wazuh-manager
```

### T8. Review the lab validation

In **Security Events**, look for the rule `115006` event and an enriched event from `115008` or `115009`. Compare the endpoint, task name, and action. The source notes report that the T1053.005 lab simulation produced an alert and exposed the scheduled task details in the dashboard.

## 6. Key Concepts

- A registry event can flag task creation. The task definition adds context about what Windows is configured to run.
- An enriched alert describes the configured action. Use execution telemetry to determine whether it ran.
- Suppressions should match a known source precisely so analysts can still see other task creation events.

## 7. SOC / Real-World Relevance

Review the host, task name and path, configured action, and creation time. Compare them with approved administrative activity before deciding whether to escalate.

## 8. Quick Reference

| Item | Where to check |
| --- | --- |
| Agent and collection | `WazuhSvc` and `/var/ossec/etc/shared/default/agent.conf` |
| Task creation | Rule `115006` |
| Task details | `logs\scheduled-tasks.log` and rules `115008` / `115009` |

## 9. Common Mistakes & Troubleshooting

- **Agent inactive.** Check the manager address and Windows agent service.
- **Task creation alert missing.** Check that Sysmon forwards registry events and supplies the fields expected by the rule.
- **Task details missing.** Check the collector output, the log path, and whether Wazuh decoded the JSON fields.

## 10. Conclusion

The lab connects Sysmon task creation events to Wazuh alerts.

Task metadata gives analysts the executable and arguments to review.

Together, these records help triage potential scheduled-task persistence.
