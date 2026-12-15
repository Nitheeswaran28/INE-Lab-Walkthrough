# Squid Recon: Basics

## 1. Lab Overview

Identify a Squid HTTP proxy and review how its authentication and destination rules affect access to a web service on the proxy host.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The assigned Kali terminal and proxy are on the dedicated lab network. The proxy address ends in `.3`. Substitute that address for `LAB_HOST`. The gateway ending in `.1` is outside the exercise scope.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Identify the proxy] --> B[Review the authentication result]
    B --> C[Correlate Apache and proxy evidence]
```

## 4. Tools Used

- **Nmap** identifies the proxy listener and version.
- **curl** can check HTTP proxy responses against an approved destination.

## 5. Task-by-Task Walkthrough

### T1. Identify the Squid version

Record the TCP port and version from the specific proxy listener. Keep that product fingerprint separate from headers returned by the origin.

```bash
nmap -sV -p 3128 LAB_HOST
```

The PDF reports **Squid 3.5.12** on **TCP 3128**.

### T2. Determine whether authentication was required

On the approved origin request, record whether the proxy challenged the client and which HTTP status was returned. Check the proxy log for the authentication decision.

The PDF answers **yes** to the lab's open-authentication question. The documented request was accepted without proxy credentials. Access rules can differ by destination or client, so this observation applies to the tested request.

For a routine proxy check, send a request without credentials to an approved test origin. An HTTP `407 Proxy Authentication Required` response indicates an authentication challenge for that request.

```bash
curl -i --proxy http://LAB_HOST:3128 http://APPROVED_TEST_ORIGIN/
```

### T3. Identify the local Apache listener

With host access, compare Apache's listener and port with the proxy destination in the reported event. Check the bound address as well as TCP 1337.

The PDF reports Apache on **TCP 1337** on the proxy host. With administrative access, verify the listening address and port against the host's socket inventory or Apache configuration.

### T4. Record the flag

Record the flag as the supplied solution's result and associate it with the local Apache response. In an investigation, correlate proxy and origin records by timestamp and destination.

The PDF reports that the proxy forwarded the request to the local Apache service and the response contained the flag.

**Flag** `84b321a74d69045cf4ff0270ea7ad4e5`

![INE flag prompt](images/lab-flag.png)

### Interpret the proxy and origin responses

1. Capture the request destination, status code, and headers. A 407 is an authentication challenge from the proxy, while an origin can issue its own 401.
2. An unauthenticated success demonstrates the decision for that one client and destination. Compare it with the matching Squid access rule before describing the entire proxy as open.
3. For the local Apache finding, compare its bound address and port with the destination recorded by Squid. This identifies how the proxy and origin logs describe the same request.

## 6. Key Concepts

A forwarded request originates from the proxy's network position. A service that listens locally can still be reachable through a proxy whose destination rules permit it.

## 7. SOC / Real-World Relevance

Correlate proxy and Apache access logs by timestamp, destination, and response status. Review authentication coverage and restrict forwarding to loopback and internal destinations unless explicitly required.

## 8. Quick Reference

| Item | PDF result |
| --- | --- |
| Proxy listener | TCP 3128 |
| Squid version | 3.5.12 |
| Credentials required for the tested request | No |
| Local Apache listener | TCP 1337 |

## 9. Common Mistakes & Troubleshooting

- Distinguish the port accepting client proxy traffic from the origin service port.
- Attribute a `407` to proxy authentication and a `401` to origin authentication.

## 10. Conclusion

The lab shows how a proxy's destination rules can expose a service on its own host even when that service is local.

[Source notes](lab-source.md)
