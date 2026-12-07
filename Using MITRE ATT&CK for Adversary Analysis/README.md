# Using MITRE ATT&CK for Adversary Analysis

## 1. Lab Overview

Map observed Windows behaviors in ATT&CK Navigator. Compare them with the techniques documented for APT28 and APT41 to prioritize follow-up.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The Ubuntu lab machine runs Navigator in Docker. Open Firefox on that machine and visit `http://localhost:4200`. Use the lab's **Enterprise ATT&CK v17.1** matrix.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Map observed Windows techniques] --> D[Compare scored layers]
    B[APT28 layer] --> D
    C[APT41 layer] --> D
    D --> E[Review overlap and validate detection gaps]
```

## 4. Tools Used

- **Firefox** opens the local Navigator instance.
- **ATT&CK Navigator** displays, scores, and combines technique layers.

## 5. Task-by-Task Walkthrough

### T1. Map the observed techniques

Create an Enterprise layer named **MyTTPs**. In **Layer Controls → Filters**, select **Windows**. Under **Selection Controls → Selection Behavior**, turn off **Select techniques across tactics** so you can select the intended tactic cell. Hold **Shift** to select multiple techniques.

| Tactic | Technique | ID |
| --- | --- | --- |
| Initial Access | Valid Accounts | T1078 |
| Execution | Windows Management Instrumentation | T1047 |
| Persistence | Hijack Execution Flow (DLL) | T1574.001 |
| Defense Evasion | Deobfuscate/Decode Files or Information | T1140 |
| Credential Access | Steal Web Session Cookie | T1539 |
| Lateral Movement | Lateral Tool Transfer | T1570 |
| Collection | Automated Collection | T1119 |
| Command and Control | Multi-stage Channels | T1104 |
| Exfiltration | Exfiltration Over C2 Channel | T1041 |
| Impact | Data Encrypted for Impact | T1486 |

Set the gradient range to **1–4** and add the lab's `#43c8bb` color. Assign the selected techniques a score of **1**.

![Task 1 technique list and environment](images/task-1-observed-techniques.png)

### T2. Create the threat actor layers

Create two Enterprise layers named **APT28** and **APT41**, both filtered to Windows. In **Selection Controls → Search & Multiselect**, select each actor under **Threat Groups** in its own layer. Use the same gradient range and score the selected techniques **2** for APT28 and **3** for APT41.

![Task 2 threat actor layer instructions](images/task-2-threat-actor-layers.png)

### T3. Compare overlap

Open **Create Layers from Other Layers**. Use **Enterprise ATT&CK v17.1**, import the **MyTTPs** gradient, and create two pairwise comparisons. Apply the Windows filter to each result.

| Comparison | Expression | Overlap score |
| --- | --- | --- |
| MyTTPs and APT28 | `a + b` | 3 |
| MyTTPs and APT41 | `a + c` | 4 |

Set the corresponding overlap color to `#922995` in each result. The supplied solution reports more overlap with **APT41**. Treat this as an investigation lead and corroborate it with case-specific evidence before attributing the activity.

![Task 3 overlap analysis instructions](images/task-3-overlap.png)

## 6. Key Concepts

- **TTPs** are tactics, techniques, and procedures. Technique IDs help compare behavior across reports.
- **Layer scores** distinguish source layers and intersections in this exercise.
- **Technique overlap** shows shared documented behavior. Detection coverage requires checking available telemetry and testing detections.

## 7. SOC / Real-World Relevance

Use the comparison to prioritize investigation and detection testing. The lab notes flag Privilege Escalation, Credential Access, and Discovery for review. Compare those tactics against existing telemetry and tested rules to determine coverage.

## 8. Quick Reference

| Layer | Score |
| --- | --- |
| MyTTPs | 1 |
| APT28 | 2 |
| APT41 | 3 |

## 9. Common Mistakes & Troubleshooting

- **Techniques appear under unintended tactics.** Check selection behavior before scoring the observed layer.
- **The combined matrix is too broad.** Reapply the Windows filter after creating it.
- **Overlap colors look wrong.** Verify the expression, variable assignments, and gradient range.

## 10. Conclusion

The three layers let me compare observed Windows techniques with two documented actor profiles.

The lab reports stronger overlap with APT41, which provides a lead for investigation.

The exercise also identified tactics to review for detection coverage.

[Source notes](lab-source.md)
