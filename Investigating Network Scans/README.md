# Investigating Network Scans

## 1. Lab Overview

Analyze three Wireshark captures to distinguish TCP connect, half-open SYN, and idle scans. Compare packet headers to investigate a potentially spoofed source address.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

Open Wireshark and look for `1.pcapng`, `2.pcapng`, and `idle.pcapng` under `Desktop/Module7/Lab21/`.

![INE lab tasks](images/lab-tasks.png)

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Inspect SYN probes] --> B[Compare handshake sequences]
    B --> C[Check source IP, MAC, and TTL]
    C --> D[Correlate apparent and likely sources]
```

## 4. Tools Used

- **Wireshark** filters the captures and displays TCP flags, IP headers, and Ethernet addresses.

## 5. Task-by-Task Walkthrough

### T1. Analyze `1.pcapng`

Use the SYN filter to identify the likely scanner, then inspect TCP port 80.

```wireshark
tcp.flags.syn==1 and tcp.flags.ack==0
tcp.port==80
```

Run the filters separately. The notes identify `192.168.153.133` as the source of most SYN packets and `192.168.153.130` as the target. Port 80 replied with SYN-ACK, and the scanner sent ACK before resetting the connection. That completed handshake is consistent with a **TCP connect scan**.

To identify more open ports, review SYN-ACK responses from the target. For closed-port candidates, match a target reset to its initiating SYN and check that the reset came from the target. The supplied notes identify port **80** as open but leave the remaining examples to verify in the capture.

### T2. Analyze `2.pcapng`

```wireshark
tcp.port==445
```

The same source and target appear in the notes. This time, the scanner reset the connection after the target's SYN-ACK, before completing the handshake. That sequence is consistent with a **half-open SYN scan**.

### T3. Analyze `idle.pcapng`

```wireshark
tcp.flags.syn==1 and tcp.flags.ack==0
tcp.flags.syn==1 and tcp.flags.ack==1 and ip.src==192.168.153.130
```

The probes appear to come from `192.168.153.140` and target `192.168.153.130`. The notes report repeated segments and identify the pattern as an **idle scan** after comparing headers in the next task. Read the target's source ports in the SYN-ACK results for examples of open ports. The source text gives no exact list of ports scanned in this capture.

### T4. Check whether the apparent source was spoofed

```wireshark
ip.src==192.168.153.140
eth.src==00:0c:29:20:bc:14 and !(ip.addr==192.168.153.140)
```

Compare frames **56** and **57** using the first filter. The notes report that the SYN and RST share an IP source but differ in source MAC and TTL. The second filter links the SYN's Ethernet source to traffic associated with `192.168.153.133`. Together, the packet observations support `192.168.153.133` as the likely scanner and `192.168.153.140` as the apparent source in the idle scan.

## 6. Key Concepts

- A **TCP connect scan** completes the TCP handshake on a responsive port.
- A **half-open SYN scan** can reset after the SYN-ACK, before completing the handshake.
- **Source attribution** depends on capture location and corroboration. MAC and TTL differences are clues to investigate alongside packet direction and network topology.

## 7. SOC / Real-World Relevance

Preserve the capture and document the frame numbers. Before assigning responsibility, corroborate the likely source with endpoint or switch evidence from the same time window.

## 8. Quick Reference

| Capture | Reported pattern |
| --- | --- |
| `1.pcapng` | Completed handshake, followed by reset |
| `2.pcapng` | Reset immediately after SYN-ACK |
| `idle.pcapng` | Apparent source differs from the likely scanner |

## 9. Common Mistakes & Troubleshooting

- **A reset seems to indicate a closed port.** Check which host sent it and what preceded it.
- **An ACK filter returns unexpected packets.** Check the ACK flag with `tcp.flags.ack`. The `tcp.ack` field is the acknowledgment number.
- **A source address seems conclusive.** Compare the Ethernet and IP-layer fields and account for the capture point.

## 10. Conclusion

Handshake sequences distinguish the full-connect and half-open scans.

The idle capture illustrates how a source IP can mislead attribution.

Comparing frame headers and related traffic supports a more specific source assessment.

[Original source notes](lab-source.md)
