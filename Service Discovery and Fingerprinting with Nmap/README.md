# Service Discovery and Fingerprinting with Nmap

## 1. Lab Overview

Build a service inventory for five INE lab hosts. Compare host discovery, targeted port scans, service versions, and operating system fingerprints.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

Use the Kali desktop and the five assigned hosts: `demo.ine.local`, `demo2.ine.local`, `demo3.ine.local`, `demo4.ine.local`, and `demo5.ine.local`. The notes use `/root/targets` for the host list. Keep it limited to those names.

![INE lab environment and objectives](images/lab-tasks.png)

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Discover lab hosts] --> B[Check specific ports]
    B --> C[Collect service and OS fingerprints]
    C --> D[Review and organize inventory]
```

## 4. Tools Used

- **Nmap** discovers hosts and collects port, service, and OS observations.
- **Firefox** lets you inspect the application page and source for version clues.
- **Lua and Python** are used in the source to demonstrate application fingerprinting and scan reporting.

## 5. Task-by-Task Walkthrough

### T1. Discover hosts and save the results

With one assigned hostname per line in `/root/targets`, run the lab's discovery command.

```bash
nmap -iL /root/targets -PE -sn -n -oX scan.xml
```

The notes report that `demo3.ine.local` did not answer the ICMP discovery probe. A targeted check with `-Pn`, which skips host discovery, found TCP 3389 open on that host.

```bash
nmap -Pn -p 3389 -iL /root/targets
```

### T2. Compare selected TCP ports

```bash
nmap -Pn -p 135,53,21,8000 -iL /root/targets
```

| Lab host | Open ports in this four-port check |
| --- | --- |
| `demo.ine.local` | 8000 |
| `demo2.ine.local` | 21 |
| `demo3.ine.local` | All four ports were reported as filtered |
| `demo4.ine.local` | 135 |
| `demo5.ine.local` | 53 and 135 |

### T3. Collect service and OS fingerprints

```bash
nmap -sV -iL /root/targets
```

The notes report a Linux fingerprint for `demo.ine.local` and a Windows Server 2012 R2 fingerprint for `demo4.ine.local`. Record OS guesses and product versions as observations to verify against the host inventory.

### T4. Check application fingerprints and report results

The source identifies ProFTPD on port 21 of `demo2.ine.local`, with a reported backdoor finding. On `demo.ine.local` port 8000, the Ajenti login page source contained the version marker `2.1.31`. The Lua example uses an HTTP response body to look for that marker. A version marker is evidence of what the page reports. Confirm affected builds and patch status separately.

The Python example organizes Nmap output by host, protocol, port, service, state, and OS match. Use those fields when summarizing the saved inventory.

## 6. Key Concepts

- **Host discovery** determines which hosts respond to the selected probes.
- **Filtered** means the scanner could not establish whether a port was open or closed.
- **Version detection** collects service fingerprints. Verify them before using them for patch decisions.

## 7. SOC / Real-World Relevance

Compare the observed services against the expected inventory. Record where the scan ran, since a firewall can produce different results from another network segment.

## 8. Quick Reference

| Option | Purpose |
| --- | --- |
| `-iL` | Read the host list |
| `-sn` | Run host discovery without a port scan |
| `-Pn` | Skip host discovery |
| `-p` | Select ports |
| `-sV` | Probe for service and version details |
| `-oX` | Export results as XML |

## 9. Common Mistakes & Troubleshooting

- **A host misses discovery.** Check the assigned name and compare with a targeted port result.
- **A port is filtered.** Record it as filtered and verify the network path before assigning a service.
- **A version marker looks vulnerable.** Check the actual build and patch status.

## 10. Conclusion

The lab shows how to build an inventory from host discovery and targeted port checks.

Service and OS fingerprints help identify what needs verification.

Structured scan output makes findings easier to compare across hosts.

[Source notes](lab-source.md)
