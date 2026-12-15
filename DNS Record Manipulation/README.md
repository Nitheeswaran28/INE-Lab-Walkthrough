# DNS Record Manipulation

## 1. Lab Overview

Investigate a DNS server that accepted updates from unauthorized clients. Compare read-only DNS answers before and after the changes reported in the lab.

## 2. Lab Environment

The lab provides a Kali workstation and a DNS server at `192.X.Y.3`. The exercise uses the lab copy of `witrap.com`. Use the assigned lab resolver for the checks below.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Record baseline DNS answers] --> B[Review reported record changes]
    B --> C[Compare authoritative answers and update logs]
```

## 4. Tools Used

**dig** queries the DNS records. The PDF uses **nsupdate** in the simulation to demonstrate dynamic update behavior.

## 5. Task-by-Task Walkthrough

### T1. Establish the baseline

Query the authoritative lab server for both A and TXT before the approved change. Record the server, owner name, TTL, and answer to make the comparison reproducible.

![INE lab overview](images/lab-overview.png)

The PDF reports port 53 open and shows these read-only queries.

```bash
dig A witrap.com +noall +answer
dig TXT witrap.com +noall +answer
```

Record the answer, TTL, resolver, and time so you can compare them with later results.

### T2. Review the A and TXT changes

Check the resulting A answer against the approved IPv4 address and compare the TXT answer independently. A recursive resolver can continue serving cached values until the TTL expires.

The solution reports that the zone's A record was redirected to the Kali address and that its TXT content was replaced. Check the authoritative answers and update logs to determine which change the server accepted and when.

### T3. Review the subdomain and prerequisite behavior

For the subdomain, compare the record state before and after each administrative operation. If a prerequisite fails, record the response code and query the authoritative server again before interpreting the result.

The solution reports creation, modification, and deletion of a subdomain A record. It also shows an update rejected after its record-existence prerequisite failed. In the creation example, the PDF's command and narrative use different subdomain names. Verify the queried name against the update logs or zone history before treating the creation as confirmed.

### Check an authorized DNS change from both sides

1. Record the authoritative answer, TTL, and responding server before an approved change. Query the same server again afterward to separate the update from caching effects.
2. An A record maps a name to IPv4 while a TXT record stores arbitrary text. Confirm the exact record type and name when comparing results.
3. For a prerequisite failure, check the server's response and the current record state before retrying. Verify dynamic update authorization in the zone configuration.

## 6. Key Concepts

- An **A record** maps a name to an IPv4 address. A **TXT record** stores text.
- A **prerequisite** checks record state before an update. **Update authorization** determines who may submit the change.
- **TTL** affects how long resolvers can serve a cached answer after a change.

## 7. SOC / Real-World Relevance

Compare records with the approved zone state and audit dynamic update permissions. Correlate unexpected changes with request logs, then verify restored records directly against the authoritative server.

## 8. Quick Reference

| Evidence | What to record |
| --- | --- |
| Baseline A and TXT answers | Value, TTL, resolver, and time |
| Dynamic update | Request source, affected name, and server outcome |
| Prerequisite failure | Required state and observed record state |

## 9. Common Mistakes & Troubleshooting

- **Resolvers disagree.** Compare their answers with the authoritative server and account for cache TTL.
- **No answer appears.** Check the record type, queried name, and full response status before concluding the record is absent.
- **An update was rejected.** Review both authorization and prerequisite errors.

## 10. Conclusion

The lab shows how overly broad update permissions can affect DNS integrity.

Baseline answers and update logs help establish what changed.

[Source notes](lab-source.md)
