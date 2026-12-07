# Radius Recon: Dictionary Attacks

## 1. Lab Overview

Review how weak RADIUS shared secrets and user passwords can expose network authentication. The lab asks which shared secret was accepted, whether the administrator account was affected, and which additional user was discovered.

## 2. Lab Environment

The exercise provides a RADIUS server identified as `target-1` in the [supplied PDF notes](lab-source.md). The lab client has `radtest` and `radclient`.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Identify the authentication client and server] --> B[Review shared secret exposure]
    B --> C[Review affected accounts]
    C --> D[Correlate authentication records]
```

## 4. Tools Used

- **radtest** sent authentication requests in the supplied exercise.
- **radclient** was available on the lab client.
- **RADIUS server logs** provide a defensive source for reviewing requests and outcomes.

## 5. Task-by-Task Walkthrough

### T1. Review the shared secret finding

The lab starts with a known test account, `bob`. The PDF reports that a weak shared secret was accepted. The shared secret belongs to the client-server relationship. Each user has a separate password.

### T2. Record the administrator account finding

The PDF reports that the dictionary test recovered a weak password for `admin`. Record the account as affected and check for any successful requests around a burst of failures if authentication logs are available.

### T3. Identify the additional account

The PDF identifies **`auditor`** as the additional valid user. The solution also reports recovery of its password. The flag shown in the lab asks for the username.

| Lab question | Reported outcome |
| --- | --- |
| RADIUS shared secret | Weak shared secret recovered |
| Administrator password | Weak password recovered for `admin` |
| Additional valid user | `auditor` |

## 6. Key Concepts

- A **RADIUS shared secret** is configured between the authentication client and server.
- A **user password** authenticates an individual account.
- A **dictionary attack** tests likely values. Predictable shared secrets and passwords increase the risk of successful guessing.

## 7. SOC / Real-World Relevance

Compare request times, client addresses, account names, and authentication outcomes. Review unusual failures or client errors, then look for unexpected successes from the same source. If exposure is confirmed, coordinate shared-secret rotation across affected clients and reset the affected user passwords.

## 8. Quick Reference

| Evidence | What to check |
| --- | --- |
| Client configuration | Which clients are permitted and how their shared secrets are managed |
| Authentication failures | Source, account patterns, and rate |
| Successful authentication | Whether the account, source, and time match expected use |

## 9. Common Mistakes & Troubleshooting

- **A request fails.** Check reachability, client configuration, and server logs before attributing it to a user password.
- **Failures involve multiple names.** Group by client and time window to see the overall pattern.
- **Shared-secret and account exposure are both reported.** Track each separately because they require different remediation.

## 10. Conclusion

The lab illustrates the impact of predictable RADIUS shared secrets and user passwords.

The reported affected users are `admin` and `auditor`, with `bob` used as the known test account.

Client configuration and authentication logs help establish the scope of exposure.
