# NTP Recon: Basics

## 1. Lab Overview

Identify the NTP protocol version, query the server clock, and inspect the kernel and peer information that the server exposes.

## 2. Lab Environment

The lab provides a Kali terminal and an NTP server at the assigned address ending in `.3`. Substitute that address for `LAB_HOST`. The gateway ending in `.1` is outside the exercise scope.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Check UDP 123] --> B[Query the server clock]
    B --> C[Review kernel and peer information]
```

## 4. Tools Used

- **Nmap** checks the NTP service and reads its exposed metadata.
- **ntpq** queries server variables and peer associations.
- **ntpdate** queries the server and reports the local clock offset in query mode.

## 5. Task-by-Task Walkthrough

### T1. Identify the NTP version

Read the UDP state and version field separately. The source's v4 finding describes the protocol while the version column or metadata may identify the implementation.

![INE lab overview](images/lab-overview.png)

```bash
nmap -sU -sV -p 123 LAB_HOST
```

The PDF reports **NTPv4** on **UDP 123**. This result identifies the protocol version.

### T2. Read the server clock with ntpq

Query association 0 for the clock variable and record the response time and time zone used for interpreting it. A control-query restriction can prevent this lookup.

```bash
ntpq -c "rv 0 clock" LAB_HOST
```

Association `0` selects system variables. The `clock` variable reports the server's current time.

### T3. Query time with ntpdate

Use query mode to read the remote time and report offset without changing the analyst clock. Compare results captured close together to reduce apparent drift.

```bash
ntpdate -q LAB_HOST
```

The `-q` flag queries the server without changing the local clock. Inspect the reported time and offset.

### T4. Identify the reported kernel

Record the kernel string as server-reported metadata. Compare it against the host inventory if administrative access is available.

```bash
nmap -sU -p 123 --script ntp-info LAB_HOST
```

The server reports **Linux/4.15.0-32-generic** in the source walkthrough.

### T5. Count the pool servers

Review the peer output at a single point in time and count the applicable associations. Capture the rows supporting the reported total of five.

```bash
ntpq -c lpeers LAB_HOST
```

The PDF reports **5** pool servers. This count reflects the lab snapshot and can vary with the server's associations.

### Read the clock and peer evidence

1. A UDP port result is an indication of reachability. A successful time response is stronger evidence that the server is available for synchronization.
2. The ntpq clock variable reports server time while ntpdate query output also provides the estimated offset from the client. Record both with their time basis before comparing them.
3. For the peer count, inspect the association list at one point in time and distinguish upstream entries from output headers or summary lines. A changed pool can produce a different result later.

## 6. Key Concepts

The NTP time query and the control queries used for server metadata serve different purposes. A server can answer time requests while restricting access to its clock variables and peer list.

## 7. SOC / Real-World Relevance

Review exposed control responses and compare upstream peers with the approved time sources. Unexpected offsets can complicate event correlation across systems.

## 8. Quick Reference

| Item | Lab result or command |
| --- | --- |
| Service | NTPv4 on UDP 123 |
| Clock variable | `ntpq -c "rv 0 clock" LAB_HOST` |
| Query without clock adjustment | `ntpdate -q LAB_HOST` |
| Reported kernel | `Linux/4.15.0-32-generic` |
| Reported pool servers | 5 |

## 9. Common Mistakes & Troubleshooting

- A UDP scan can be inconclusive. Check whether a direct time query returns a response.
- If time queries work but metadata requests fail, check the server's control-query access policy.

## 10. Conclusion

The lab uses time and control queries to identify the NTP service and determine which host and peer details it exposes.

[Source notes](lab-source.md)
