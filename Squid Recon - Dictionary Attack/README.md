# Squid Recon: Dictionary Attack

## 1. Lab Overview

Investigate how weak Squid proxy credentials and overly broad proxy access can expose a local web service. The lab reports an authenticated request reaching Apache on the proxy host.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The exercise provides a Kali terminal and a proxy at `192.X.Y.3`. Use the address assigned to your instance. The gateway at `192.X.Y.1` is outside the exercise scope.

| Service | Port reported in the PDF |
| --- | --- |
| Squid proxy | TCP 3128 |
| Local Apache web server | TCP 1996 |

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Identify Squid authentication exposure] --> B[Review destination access]
    B --> C[Correlate proxy and Apache evidence]
```

## 4. Tools Used

The PDF uses Nmap, ProxyChains, and curl in the simulation. A defensive review uses Squid configuration and access logs alongside Apache listener and request records.

## 5. Task-by-Task Walkthrough

### T1. Record the proxy account finding

The solution reports recovery of a weak password for the Squid account `admin`. In a defensive review, group proxy authentication failures by source and account, then check for a subsequent successful request.

### T2. Identify the local web service

The PDF reports that Apache was listening locally on **TCP 1996**. Review the proxy's destination access rules and compare them with the host's listening services. Check whether authenticated clients are permitted to reach destinations intended for the proxy host itself.

### T3. Document the reported exposure

The PDF reports that an authenticated proxy request retrieved the flag from the local Apache server. Use the Squid access log and Apache request records to verify the request and its outcome if those logs are available.

![INE flag prompt](images/lab-flag.png)

## 6. Key Concepts

- **Dictionary attacks** test likely credentials. Repeated authentication failures can provide a lead.
- **Proxy authentication** identifies the client or account. Destination access rules control what that client can reach.
- **A local listener** can still be reachable through an intermediary that has access to it.

## 7. SOC / Real-World Relevance

Review both the account exposure and the allowed destination. Rotating a weak password addresses account access. Reviewing proxy rules addresses which backend services reachable clients can request.

## 8. Quick Reference

| Finding | Evidence to review |
| --- | --- |
| Weak proxy credential | Failed and successful Squid authentication records |
| Local Apache service | Host listener configuration and Apache logs |
| Request forwarded to Apache | Squid destination and corresponding web server request |

## 9. Common Mistakes & Troubleshooting

- **Port numbers are mixed up.** Squid used 3128. Apache used 1996.
- **An authentication success is the only record.** Check the requested destination and response before concluding that Apache was reached.
- **Apache shows a local source.** Use proxy logs to identify the requesting client and account.

## 10. Conclusion

The lab reports weak credentials for the Squid proxy account.

The authenticated proxy could reach Apache on the proxy host.

The two findings show why defenders should review authentication and destination access together.

[Source notes](lab-source.md)
