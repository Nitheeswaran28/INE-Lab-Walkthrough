# Network Intrusion Analysis

## 1. Lab Overview

Investigate a suspected FTP account compromise using a packet capture. Trace the activity from port scanning and login attempts to file transfers, a suspected web backdoor, and follow-on traffic.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

Ubuntu provides Wireshark and the capture at `/root/Desktop/intrusion-analysis.pcapng`. The [lab notes](lab-source.md) identify `10.0.0.101` as the suspicious client and `10.0.0.222` as the server.

![INE lab objectives and environment](images/lab-tasks.png)

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Review TCP conversations] --> B[Trace FTP logins]
    B --> C[Identify downloads and uploads]
    C --> D[Correlate HTTP and follow-on TCP traffic]
```

## 4. Tools Used

Use **Wireshark** to filter packets, inspect TCP conversations, and follow streams.

## 5. Task-by-Task Walkthrough

### T1. Identify scanning and FTP login attempts

Open the capture and select **Statistics → Conversations → TCP**. The notes show `10.0.0.101` contacting many destination ports, which is consistent with a scan. Filter SYN-ACK responses from `10.0.0.222` to identify the active service.

```wireshark
ip.src==10.0.0.222 and tcp.flags==0x12
ftp
```

The notes highlight FTP on port 21 and repeated login attempts. Compare the request and response sequence in the FTP control stream.

### T2. Identify the compromised account

```wireshark
frame contains "Login successful"
```

Follow the matching TCP stream and check which username preceded the successful response. The notes identify `ftpuser`. Plain FTP exposes login details in the control stream, so handle the capture as sensitive evidence.

### T3. Identify requested downloads

```wireshark
ip.src==10.0.0.101 and frame contains "RETR"
```

The notes identify `gitconfig` and `config.db` among the downloaded files. FTP `RETR` shows what the client requested. Check the server response and data transfer to verify completion.

### T4. Investigate the suspected backdoor

```wireshark
ip.src==10.0.0.101 and frame contains "STOR"
ftp-data
ip.src==10.0.0.101 and ip.dst==10.0.0.222 and http
tcp.port==4444 and ip.src == 10.0.0.101
```

Run each filter separately. The notes report an upload of `shell.php`, identify the transferred content as a PHP reverse shell, and describe a later HTTP 200 response. Follow the matching port 4444 stream to check both directions. The notes report command activity in that stream, which provides stronger evidence of access than the HTTP response alone.

## 6. Key Concepts

- **FTP control traffic** contains login and transfer requests. **FTP data traffic** carries file contents.
- **SYN-ACK** marks a handshake response. Review application traffic for evidence of what the client did next.
- **HTTP 200** records a successful HTTP response. Correlate it with follow-on traffic to assess execution.

## 7. SOC / Real-World Relevance

Record the source and destination addresses, affected account, filenames, and packet references so another analyst can reconstruct the incident.

## 8. Quick Reference

| Goal | Wireshark view |
| --- | --- |
| Spot port scanning | TCP Conversations |
| Review logins and transfer requests | FTP control stream |
| Inspect transferred contents | FTP data stream |
| Check backdoor activity | HTTP and port 4444 TCP streams |

## 9. Common Mistakes & Troubleshooting

- **No login matches.** Confirm the filter uses `frame contains` with a space.
- **Transfer result is unclear.** Review both the control response and matching data stream.
- **One side of the stream is missing.** Use **Follow TCP Stream** to see both directions.

## 10. Conclusion

The capture ties repeated FTP login attempts to a successful `ftpuser` login.

It shows sensitive file downloads and an upload of `shell.php`.

Follow-on TCP traffic helps assess the suspected backdoor access.
