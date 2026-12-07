# Investigating Network Attacks

## 1. Lab Overview

Use Wireshark to investigate five network captures. Compare the symptoms with packet evidence, identify likely attack types, and record where attribution needs more evidence.

![INE lab scenario](images/lab-overview.png)

## 2. Lab Environment

The five captures are in `Desktop/Module7/Lab22/`. The IT gateway is `192.168.153.2`. The web server is `192.168.153.154`.

![INE lab tasks and capture paths](images/lab-tasks.png)

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Open each capture] --> B[Identify unusual protocols and traffic volume]
    B --> C[Inspect replies and follow streams]
    C --> D[Record findings and mitigation]
```

## 4. Tools Used

- **Wireshark** for protocol statistics, display filters, packet headers, and TCP stream reconstruction.

## 5. Task-by-Task Walkthrough

Findings come from the [original source notes](lab-source.md). The packet captures were available in the INE lab environment.

### T1. HR — Suspected MAC flooding

Open `1.HR_Dept.pcapng`. The notes describe many low-content packets with addresses outside the expected segment. Inspect Ethernet source addresses for a burst of distinct MAC addresses. The lab assesses the traffic as **MAC flooding**, which can increase unknown-unicast flooding and degrade network performance. Check switch MAC-table utilization and port-security events for corroboration.

### T2. IT — Suspected ARP poisoning

Open `2.IT_Dept.pcapng` and apply the display filter.

```wireshark
arp
```

Compare replies claiming the gateway IP `192.168.153.2`. The notes show an initial mapping to `00:50:56:eb:f7:91` and repeated unsolicited replies claiming `00:0c:29:20:bc:14`. The notes also associate the suspect MAC with a packet using IP `192.168.153.154`. Verify the legitimate binding and trace the suspect MAC to a switch port before attributing the activity. Dynamic ARP Inspection can help enforce legitimate bindings.

### T3. Web server — Suspected SYN flood

Open `3.WebServer.pcapng` and inspect the traffic to TCP port 80.

```wireshark
ip.addr==192.168.153.154 and tcp.dstport==80
```

The notes report a high number of SYN packets and connections that fail to complete. Compare both directions of individual flows and check the server's connection backlog and availability records. The reported pattern is consistent with a **SYN flood**. The capture does not establish the attacker's IP.

### T4. Legal — Suspected DHCP starvation

Open `4.Legal_Dept.pcapng`. Review the DHCP or BOOTP statistics and compare Discover and Offer traffic. The notes describe a client with a self-assigned address and a large number of Discover messages, while the server continued to send Offers. The lab assesses **DHCP starvation**. Check DHCP lease utilization and switch-port records to corroborate the incident. DHCP message rate limiting on access ports can help mitigate it.

### T5. Management — Suspicious remote shell

Open `5.MGT_Dept.pcapng`. Check **Statistics → Protocol Hierarchy** for traffic Wireshark labels as Data.

```wireshark
data
```

Follow the relevant TCP stream. The notes describe a session to `192.168.153.154:6666` that showed creation of a `Manager` account and its addition to the Administrators group. Review endpoint account and group audit logs to verify the changes.

## 6. Key Concepts

- **MAC flooding** targets the switch's address table. **ARP poisoning** targets host address mappings.
- **SYN flooding** can exhaust connection resources. **DHCP starvation** can exhaust address leases.
- **Protocol Hierarchy** provides a starting point for investigating traffic Wireshark could not classify.

## 7. SOC / Real-World Relevance

Record the affected segment and preserve each capture. Use switch, DHCP, and endpoint logs to check the impact and source before containment.

## 8. Quick Reference

| Capture | First place to look |
| --- | --- |
| HR | Ethernet source addresses |
| IT | ARP replies claiming the gateway |
| Web server | TCP handshakes targeting port 80 |
| Legal | DHCP or BOOTP statistics |
| Management | Protocol Hierarchy and TCP stream |

## 9. Common Mistakes & Troubleshooting

- **One ARP reply looks suspicious.** Compare the claimed mapping with the known gateway binding and other replies.
- **SYN traffic is high.** Compare completed and incomplete connections before assessing a flood.
- **A stream shows an account change.** Check endpoint audit logs for the result and account context.

## 10. Conclusion

The captures illustrate four suspected attacks affecting network access or performance.

The Management capture adds evidence of a remote shell and possible changes to administrator access.

Each finding provides specific records to check before confirming impact or assigning a source.
