# Windows Event Log Analysis for IR

## 1. Lab Overview

Collect Windows event logs, build a timeline, and use Sigma rule matches to prioritize incident response leads.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The Windows endpoint has an existing `C:\Users\Administrator\Desktop\Exports` folder for evidence. EvtxECmd, Timeline Explorer, and Chainsaw are under `C:\Users\Administrator\Desktop\Tools`.

![INE lab tasks](images/lab-tasks.png)

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Export Windows logs to EVTX] --> B[Parse Security and Sysmon into CSV]
    B --> C[Build a timeline in Timeline Explorer]
    A --> D[Hunt the Sysmon EVTX with Chainsaw]
    D --> C
```

## 4. Tools Used

- **wevtutil** exports Windows event channels.
- **EvtxECmd** converts EVTX records to CSV.
- **Timeline Explorer** sorts and filters the resulting records.
- **Chainsaw** applies Sigma rules to the original EVTX logs.

## 5. Task-by-Task Walkthrough

### T1. Export the event logs

Open Command Prompt as administrator. Export the four channels to the lab's existing `Exports` folder.

```cmd
wevtutil epl Security C:\Users\Administrator\Desktop\Exports\Security.evtx
wevtutil epl System C:\Users\Administrator\Desktop\Exports\System.evtx
wevtutil epl Application C:\Users\Administrator\Desktop\Exports\Application.evtx
wevtutil epl Microsoft-Windows-Sysmon/Operational C:\Users\Administrator\Desktop\Exports\Sysmon.evtx
```

Confirm that all four EVTX files are present.

### T2. Convert Security and Sysmon logs to CSV

```cmd
cd C:\Users\Administrator\Desktop\Tools\EvtxECmd
EvtxECmd.exe -f C:\Users\Administrator\Desktop\Exports\Security.evtx --csv C:\Users\Administrator\Desktop\Exports\Security
EvtxECmd.exe -f C:\Users\Administrator\Desktop\Exports\Sysmon.evtx --csv C:\Users\Administrator\Desktop\Exports\Sysmon
```

The `-f` flag selects the input file. The `--csv` flag selects the output folder. Verify that each folder contains a CSV.

### T3. Build the timeline

Open the Sysmon CSV in Timeline Explorer. Sort by `TimeCreated`, then filter for Event ID `1` and rows containing `powershell` in **Executable Info**. Review `Image` and `CommandLine` when available. Use the Security CSV to look for related logon activity.

The [lab source notes](lab-source.md) report PowerShell activity consistent with downloading and running a Mimikatz implementation. Treat this as a lead for credential-access investigation. Correlate nearby events to establish what happened.

### T4. Hunt for Sigma matches

In an elevated Command Prompt, change to the Chainsaw folder and run the supplied hunt.

```cmd
cd C:\Users\Administrator\Desktop\Tools\chainsaw_all_platforms+rules\chainsaw
.\chainsaw_x86_64-pc-windows-msvc.exe hunt C:\Users\Administrator\Desktop\Exports\Sysmon.evtx -s C:\Users\Administrator\Desktop\Tools\chainsaw_all_platforms+rules\chainsaw\sigma\ --mapping C:\Users\Administrator\Desktop\Tools\chainsaw_all_platforms+rules\chainsaw\mappings\sigma-event-logs-all.yml --csv --output Output\sysmon
```

Open the CSV results in Timeline Explorer. Review the rule name, timestamp, and associated event fields. The command uses `Sysmon.evtx`. The source notes mention `Security.evtx` in the description below that command.

## 6. Key Concepts

- **EVTX exports** retain the original event records. CSVs provide a working view for analysis.
- **Sysmon Event ID 1** records process creation. Use the process and command-line fields to investigate suspicious launches.
- **Sigma matches** flag records that meet rule conditions. Review the underlying event before assigning significance.

## 7. SOC / Real-World Relevance

Keep the raw exports alongside parsed and detection outputs. A second analyst can retrace a finding from the rule match to the original event and place it in the incident timeline.

## 8. Quick Command Cheat Sheet

| Task | Command or filter |
| --- | --- |
| Export a channel | `wevtutil epl` |
| Parse one EVTX | `EvtxECmd.exe -f` with `--csv` |
| Find Sysmon process starts | `EventID = 1` |
| Hunt with Sigma | Chainsaw `hunt` with `-s` and `--mapping` |

## 9. Common Mistakes & Troubleshooting

- **Export fails.** Verify administrator access and the destination folder. If Sysmon is missing, check that its Operational channel exists.
- **CSV is missing.** Verify the EVTX input path and the corresponding output folder.
- **Timeline events seem out of order.** Sort by `TimeCreated` and check that timestamps use the same time basis before comparing logs.
- **Chainsaw produces no matches.** Check the input log, rules directory, and mapping file, then inspect the records directly.

## 10. Conclusion

The lab follows Windows event evidence from collection to timeline analysis.

Process and logon records help put suspicious PowerShell activity in context.

Sigma matches give analysts leads to validate against the original logs.
