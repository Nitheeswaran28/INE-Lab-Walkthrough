# Radius Recon: Basics

## 1. Lab Overview

Identify the RADIUS authentication and accounting services and review how a client shared secret differs from a user credential.

## 2. Lab Environment

The PDF calls the RADIUS host `target-1`. Run the service checks from the assigned lab client.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Check authentication and accounting ports] --> B[Review client authentication]
    B --> C[Compare user authentication outcomes]
```

## 4. Tools Used

- **Nmap** checks the assigned UDP ports.
- **radclient** and **radtest** supplied the client and account test results described in the PDF.

## 5. Task-by-Task Walkthrough

### T1. Check the two RADIUS services

Check UDP 1812 and 1813 independently. Label the authentication and accounting tests before interpreting any responses, especially where Nmap reports an ambiguous UDP state.

![INE lab questions](images/lab-questions.png)

```bash
nmap -sU -p1812 target-1
nmap -sU -p1813 target-1
```

| Service | Port | PDF result |
| --- | --- | --- |
| Authentication | UDP 1812 | Running |
| Accounting | UDP 1813 | Running |

### T2. Review the shared-secret finding

Compare the observed exchange with the authorized definition of the RADIUS client. Record the client identity and whether the shared-secret check succeeded without copying the secret.

The PDF reports that one of the candidate shared secrets was accepted. This value belongs to the client-server relationship. Review the server's authorized client configuration to verify that relationship.

### T3. Compare user authentication outcomes

Review accepted and rejected responses by supplied test pair. Record admin and bob as accepted and support as the rejected pair. Consult account records before inferring whether the username exists.

The PDF reports that the supplied test pairs for `admin` and `bob` were accepted and the pair for `support` was rejected. The lab expects `support` as the username answer. In an investigation, a rejected pair alone leaves open whether the username exists.

### Correlate client and user decisions

1. Build a small table with the observed port, RADIUS response, username, and server-side reason for each supplied test. UDP reachability alone does not establish authentication success.
2. Inspect the authorized client definition before interpreting account tests. A client-side configuration mismatch and a rejected user credential can look similar from the requesting machine.
3. The lab expects support for the rejected pair. Check the authoritative account directory before making a claim about whether that username exists.

## 6. Key Concepts

- **Authentication** checks user access. **Accounting** records session activity.
- The **shared secret** belongs to a RADIUS client-server pair. A **user credential** belongs to an account.
- UDP scan results can be inconclusive. Confirm uncertain results in server or packet records.

## 7. SOC / Real-World Relevance

Correlate the requesting client, username, time, and authentication outcome. Review client configuration or transport errors before attributing a failed exchange to a user password.

## 8. Quick Reference

| Item | Lab result |
| --- | --- |
| Authentication | UDP 1812 |
| Accounting | UDP 1813 |
| Rejected test pair | `support` |

## 9. Common Mistakes & Troubleshooting

- **The UDP scan is inconclusive.** Check server listener records or packet responses.
- **A user request is rejected.** Verify the client configuration and the server's logged reason.

## 10. Conclusion

The lab identifies separate RADIUS services for authentication and accounting.

The reported results show why client and user authentication should be reviewed separately.

[Source notes](lab-source.md)
