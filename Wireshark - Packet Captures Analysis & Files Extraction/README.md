# Wireshark: Packet Captures Analysis & Files Extraction

## 1. Lab Overview

Inspect a packet capture in Wireshark, reconstruct an HTTP conversation, and save an object transferred in the capture.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The Kali desktop has Wireshark and a **PCAPs** folder. Use the supplied capture **HTTP - Basic Authentication.pcap**.

![INE lab environment and objective](images/lab-tasks.png)

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Open the PCAP] --> B[Inspect frame 4]
    B --> C[Filter HTTP and follow frame 83]
    C --> D[Export the object associated with frame 43]
```

## 4. Tools Used

- **Wireshark** opens the capture, dissects packets, follows TCP streams, and exports HTTP objects.

## 5. Task-by-Task Walkthrough

### T1. Open the capture and inspect frame 4

In Wireshark, select **File → Open**, then choose the capture from **Desktop → PCAPs**. Select frame **4** before applying filters. Compare the timestamp, source and destination IP addresses, protocol, and length in the packet list. Expand the Ethernet and transport layers in the packet details to view MAC addresses and ports.

### T2. Filter for HTTP

Enter this expression in the display filter bar.

```wireshark
http
```

This narrows the visible list to packets Wireshark identifies as HTTP. Clear the filter to return to the full capture.

### T3. Reconstruct the conversation from frame 83

Right-click frame **83** and select **Follow → TCP Stream**. Read the request and response headers, then scroll to inspect the HTML body shown in the stream. Wireshark reassembles the conversation across multiple packets.

### T4. Export the HTTP object associated with frame 43

Close the stream window. Open **File → Export Objects → HTTP**, select the row associated with frame **43**, and click **Save**. Save the object to the Desktop and confirm that it appears there. Inspect it as data in the lab environment.

## 6. Key Concepts

- A **PCAP** stores traffic captured at a particular point and time.
- A **display filter** changes what you see while preserving the capture.
- **Follow TCP Stream** shows the conversation. **Export Objects** saves individual decoded objects.

## 7. SOC / Real-World Relevance

Record the capture name and frame numbers so another analyst can locate the same evidence. Plain HTTP captures can contain sensitive headers and content, so handle the original capture and exports as evidence.

## 8. Quick Reference

| Goal | Wireshark action |
| --- | --- |
| Inspect packet metadata | Select frame 4 |
| Show HTTP packets | Apply the `http` display filter |
| View the reconstructed conversation | Follow the TCP stream for frame 83 |
| Save a transferred object | Export HTTP objects and select the row for frame 43 |

## 9. Common Mistakes & Troubleshooting

- **A frame is missing.** Clear the display filter and check the frame number in the original capture.
- **The stream shows more than one message.** Use the HTTP headers to identify the relevant response.
- **The export is missing.** Check that you selected **HTTP** under **Export Objects** and confirm the save location.

## 10. Conclusion

The lab shows how to identify packet metadata and isolate HTTP traffic.

Following a TCP stream reveals the reconstructed request and response.

Export Objects saves a transferred file for later examination.

[Source notes](lab-source.md)
