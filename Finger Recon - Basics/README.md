# Finger Recon: Basics

## 1. Lab Overview

Inspect what a Finger service exposes about user accounts and identify which fields reveal contact details, activity, and project information.

## 2. Lab Environment

The lab provides a Kali terminal and a Finger server at the assigned address ending in `.3`. Use the address from your own session for `LAB_HOST`. The gateway ending in `.1` is outside the exercise scope.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Review the reported account count] --> B[Query named lab accounts]
    B --> C[Compare profile fields and locate flags]
```

## 4. Tools Used

- **Finger client** retrieves the profile for a named lab account.

## 5. Task-by-Task Walkthrough

### T1. Review the account count

Record the supplied list as the denominator for the lab count. Preserve the reported 27 matches and distinguish confirmed account responses from connection or service failures.

![INE lab overview](images/lab-overview.png)

The source reports **27** accounts matching the supplied user list. This is the count for that list.

### T2–T3. Inspect contact and display-name fields

Compare the login field with the displayed full name before recording each flag. For the office phone, copy the contact field attached to the admin response.

```bash
finger admin@LAB_HOST
finger gopher@LAB_HOST
finger diag@LAB_HOST
finger webmaster@LAB_HOST
```

The `admin` office phone in the source is `989-905-2731`. The display names of `gopher`, `diag`, and `webmaster` contain the three flags.

| Flag | Value reported in the PDF |
| --- | --- |
| 1 | `098F6BCD4621D373CADE4E832627B4F6` |
| 2 | `F765F7A0A169F4F6654EE72A84A9EB` |
| 3 | `C4CA4238A0B923820DCC509A6F75849B` |

![INE flag prompts](images/lab-flags.png)

### T4–T8. Review forwarding, project, PGP, plan, and login details

Check tom's forwarding field, tim's project and login fields, jim's PGP information, and jil's plan individually. Preserve the login timestamp as displayed because the source does not give its year or time zone.

```bash
finger tom@LAB_HOST
finger tim@LAB_HOST
finger jim@LAB_HOST
finger jil@LAB_HOST
finger john@LAB_HOST
```

| Task | Field | Source result |
| --- | --- | --- |
| 4 | Mail forwarding for `tom` | `camilia` |
| 5 | Project for `tim` | `FingerReconLab` |
| 6 | Account with a PGP key among the five named users | `jim` |
| 7 | Plan for `jil` | `Call John` |
| 8 | Login date and time for `tim` | `Dec 18 07:52` |

### Distinguish the account and profile fields

1. When comparing results, record the login identifier separately from the display name. The lab puts the flags in display names.
2. Mail forwarding, plan text, and key information are different fields. Record the exact field that supports each answer instead of treating a mention of a second user as proof of forwarding.
3. A reported login time without a year or time zone is relative to the lab output. Preserve the displayed value and obtain supporting session logs if a precise timestamp is needed.

## 6. Key Concepts

A Finger response can expose both system activity and profile information. The display name can differ from the login name, and the fields returned depend on the service configuration.

## 7. SOC / Real-World Relevance

Review whether the Finger listener is needed. If retained, restrict which networks can reach it and check which profile fields it exposes.

## 8. Quick Reference

| Item | Evidence |
| --- | --- |
| Matching accounts | 27 in the source exercise |
| Flag locations | Display names of `gopher`, `diag`, and `webmaster` |
| Named profile lookup | `finger USER@LAB_HOST` |

## 9. Common Mistakes & Troubleshooting

- Check the display name as well as the login name when looking for the flags.
- Treat the login timestamp as an observation from the source capture. It may differ in another session.

## 10. Conclusion

The lab shows how a single service can expose details about accounts, work activity, and login history.

[Source notes](lab-source.md)
