# TFTP Recon: Basics

## 1. Lab Overview

Identify a TFTP listener and use an interactive client to inspect transfers and verify the server's read and write behavior.

## 2. Lab Environment

The lab provides a Kali terminal and a TFTP server at the assigned address ending in `.3`. Use the address from your session. The gateway ending in `.1` is outside the exercise scope.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Check UDP 69] --> B[Inspect client settings]
    B --> C[Compare transfers with tracing enabled]
    C --> D[Review readable files and verify write policy]
```

## 4. Tools Used

- **Nmap** checks the TFTP listener.
- **Interactive TFTP client** reads and writes files and displays transfer traces.

## 5. Task-by-Task Walkthrough

### T1. Confirm the service port

Confirm that the assigned host answers as a TFTP listener on UDP 69. Record the port scan separately from subsequent transfers, which may use another UDP port.

![INE Skill Dive lab overview](images/lab-overview.png)

The walkthrough reports TFTP on **UDP 69**. Check the assigned lab host by substituting its address for `LAB_HOST`.

```bash
nmap -sU -p 69 LAB_HOST
```

### T2–T4. Select the server and inspect client settings

Select the peer, list the help commands, and save the status before toggling verbose output. Check status again so the mode change is visible.

Launch `tftp`. At the client prompt, select the peer, list commands, check settings, and toggle verbose output.

```text
connect LAB_HOST
?
status
verbose
```

The client selects a peer with `connect`. A successful transfer provides stronger evidence of reachability.

### T5–T6. Compare a download with packet tracing

Retrieve the supplied flag fixture once in the baseline state and once with trace enabled. Compare the request, data block numbering, and acknowledgments.

```text
get flag
trace
get flag
```

The second transfer shows the packet exchange, including read requests, data, and acknowledgments. Use `status` to check the current trace setting before toggling it.

### T7 and T9. Verify uploads with a harmless fixture

Upload the harmless router.bin fixture only if the lab server permits it. Compare byte counts and, when a read-back is allowed, compare the downloaded copy's hash.

Create a dummy `router.bin` in the directory where you launch the client.

```bash
printf 'TFTP lab transfer check\n' > router.bin
```

Use binary mode and upload the fixture from the connected client. A server may reject writes or require the destination file to exist, depending on its configuration.

```text
binary
put router.bin
```

### T8. Review readable file findings

Record the three reported readable names alongside the export inventory. Check whether each filename belongs in the approved provisioning set.

The source reports three readable names: `46xxupgrade.scr`, `boot.bin`, and `default.cfg`. Compare them with the approved TFTP export inventory and verify that firmware and configuration files are intentionally exposed.

### Read the packet trace

1. Compare a transfer before and after enabling trace. The initial read or write request goes to UDP 69, and the server may return data from a different transfer port.
2. Track the block number through data and acknowledgments. A short final data block completes the exchange. An error packet tells you the server responded even though the operation failed.
3. For the dummy upload, compare the size or hash of the retrieved copy when permitted. For an access error, check write policy and whether the server requires the destination to exist.

## 6. Key Concepts

- TFTP uses UDP 69 for the initial request. A transfer can continue on a different UDP port.
- TFTP provides no built-in user authentication. Control read and write access through server settings and network restrictions.

## 7. SOC / Real-World Relevance

Review unexpected TFTP read and write requests against approved provisioning activity. Restrict access to managed devices and limit the files that the daemon can serve or modify.

## 8. Quick Reference

| Item | Value |
| --- | --- |
| Initial request port | UDP 69 |
| Client command list | `?` |
| Client settings | `status` |
| Output toggles | `verbose`, `trace` |
| Transfer commands | `get`, `put` |

## 9. Common Mistakes & Troubleshooting

- **UDP scan reports open or filtered.** Confirm with a known fixture or listener logs.
- **Upload returns an access violation.** Check server write policy and destination permissions.

## 10. Conclusion

Client tracing makes the TFTP exchange visible, and a harmless fixture can verify whether the server permits writes.

[Source notes](lab-source.md)
