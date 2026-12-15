# Pivoting
## 1. Lab Overview

Trace how a compromised Windows host provided a path to a second web service that Kali could not reach directly.

![INE overview](images/lab-overview.png)

## 2. Lab Environment

The exercise provides Kali, `demo1.ine.local`, and `demo2.ine.local`. The first host answered Kali's reachability check. The second did not answer the direct ping.

![INE lab environment](images/lab-tasks.png)

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Kali] --> B[First Windows host]
    B --> C[Second Windows host]
```

## 4. Tools Used

**Nmap** supplied service fingerprints. **Metasploit** was used in the lab simulation. For a defensive review, compare host, firewall, and flow records.

## 5. Task-by-Task Walkthrough

### T1. Identify the first web service

At **01:08**, the recording shows TCP 80 open on the first Windows host, with the Nmap banner `HttpFileServer httpd 2.3`. The written solution identifies this as Rejetto HTTP File Server.

![Nmap service fingerprint at 01:08](images/video-first-service-0108.png)

### T2. Reconstruct the path to the second host

The notes report that the first host was compromised, then provided access to TCP 80 on the second host. Review connection records from the first host to the second. A failed ping alone does not establish that every direct connection was blocked.

From Kali, the first host returns replies and the second times out. Record which machine sent the probes so the later second-host finding can be attributed to the correct network vantage point.

![ICMP results for both hosts at 00:45](images/video-initial-reachability-0045.png)

### T3. Record the second service and outcome

The notes report **BadBlue HTTPd 2.7** on the second host. The solution describes subsequent compromise and flag retrieval. Record the second host separately and correlate its web requests with endpoint process records.

### Show the change in reachability

1. Record the two hosts and which one was initially reachable from Kali. An unanswered ping alone leaves open the possibility that only ICMP is filtered.
2. The source's second service observation was made from a different network position. Label that vantage point in the timeline to explain why it appeared only after the first compromise.
3. Review flow logs across the network boundary and compare the originating host and destination. Verify segmentation after containment using approved connectivity tests.

## 6. Key Concepts

- **Pivoting** uses an intermediate host to reach another system.
- **Service fingerprinting** identifies the service observed from a particular network path.

## 7. SOC / Real-World Relevance

Compare connections to both hosts in time order. Check whether the first host normally reaches the second host over HTTP and whether the timing matches suspicious process activity.

## 8. Quick Reference

| Evidence | Reported result |
| --- | --- |
| First host | HTTP File Server 2.3 on TCP 80 |
| Second host | BadBlue HTTPd 2.7 on TCP 80 via the intermediate host |

## 9. Common Mistakes & Troubleshooting

- **The direct ping fails.** Compare ICMP with firewall and application records before drawing conclusions about reachability.
- **The same port appears twice.** Record each service under the host on which it was observed.

## 10. Conclusion

The first host provided a path to the second web service.
Cross-host evidence helps reconstruct that path.
The two fingerprints help responders identify the affected services.

[Source notes](lab-source.md)
