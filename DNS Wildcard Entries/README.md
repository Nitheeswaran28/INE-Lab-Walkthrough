# DNS Wildcard Entries

## 1. Lab Overview

Review DNS enumeration output for `witrap.com`. Identify wildcard responses and count the distinct IPv4 addresses associated with the returned aliases.

## 2. Lab Environment

The INE screenshot provides a Kali workstation and separate lab DNS and web roles. The PDF's example reports DNS on port 53. Use the addresses assigned to your instance, since the PDF and task screen use different example layouts.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Check the lab resolver] --> B[Review DNS enumeration output]
    B --> C[Compare aliases and IPv4 records]
    C --> D[Count distinct IPv4 addresses]
```

## 4. Tools Used

- **nslookup** supplied the reverse lookup in the PDF.
- **dnsenum** generated the DNS inventory.
- **grep** and **wc** help inspect the saved report.

## 5. Task-by-Task Walkthrough

### T1. Check the lab resolver

Use the assigned nameserver explicitly. Compare an NS or SOA response with the answer from the system resolver so the lab zone and resolver are clear.

![INE lab overview and scope](images/lab-overview.png)

```bash
ip a
cat /etc/resolv.conf
```

Identify the Kali interface and configured resolver. The PDF's reverse lookup lists names including `witrapper.com`, `public.witrap.com`, `promo.witrap.com`, and `witrap.com`.

### T2. Recognize wildcard responses

Query several invented labels at the same depth as the names being assessed. Record each full answer and look for repeated address sets or aliases.

The PDF reports that multiple random-looking subdomains returned aliases. Compare answers for unexpected names with the known names in the lab zone. A wildcard answer can make a queried name resolve even when it has no explicit record.

### T3. Review the saved results

Group the saved responses by distinct IP and retain the names that produced each one. Flag answers shared with the wildcard baseline and leave unresolved queries separate.

The PDF saves dnsenum output as `output.txt`. Inspect the alias rows and their nearby address rows.

```bash
grep 'IN CNAME' output.txt | wc -l
grep -C1 'IN CNAME' output.txt | grep 'IN A'
```

The first command counts matching alias rows. The second helps locate address rows near them. Verify each row's record type, then count each IPv4 value once. The PDF reports **four distinct IPv4 addresses** among the wildcard CNAME results.

### Establish a wildcard baseline

1. Query several freshly generated names at the same label depth against the assigned authoritative server. Compare the returned addresses and response codes.
2. Compare those answers with known names before counting distinct observed addresses. A wildcard answer makes existence of a matching explicit name uncertain.
3. Keep address sets, aliases, and errors separate when interpreting output. A timeout is neither a positive answer nor an authoritative denial.

## 6. Key Concepts

- **CNAME** identifies an alias. **A** records carry IPv4 addresses.
- **Wildcard DNS** can synthesize answers for names without explicit records.
- Several aliases can lead to the same address, so the alias count and distinct address count answer different questions.

## 7. SOC / Real-World Relevance

When building a DNS inventory, track repeated wildcard answers separately from names verified in the zone. Record the resolver and lab scope so others can reproduce the observation.

## 8. Quick Reference

| Question | Evidence |
| --- | --- |
| Which resolver is configured? | `/etc/resolv.conf` |
| Which rows are aliases? | `IN CNAME` |
| How many distinct IPv4 addresses did the PDF report? | Four |

## 9. Common Mistakes & Troubleshooting

- **Many names resolve.** Compare the answers for unexpected names to identify repeated wildcard behavior.
- **The address count looks too high.** Verify the record type and count duplicate IPv4 values once.
- **Results differ from the PDF.** Confirm the lab resolver and instance addresses.

## 10. Conclusion

The lab shows how wildcard DNS can inflate enumeration results.

Following aliases to their IPv4 records gave the PDF's result of four distinct addresses.

[Source notes](lab-source.md)
