# Discovery and Enumeration

## Lab Overview

Inventory HTTP, FTP, and printer services across three INE lab hosts, then compare what each service exposes.

![INE lab overview](images/lab-overview.png)

## Lab Environment

| Host | Service |
| --- | --- |
| `demo1.ine.local` | HTTP |
| `demo2.ine.local` | FTP and HTTP |
| `demo3.ine.local` | Raw printing with PJL on TCP 9100 |

## Investigation Walkthrough

### 1. Inventory listeners

Start with the topology and record host, port, and service from the targeted scan. Interpret TCP 9100 as the raw printer listener. Telnet was the client mentioned in the source.

![INE lab tasks](images/lab-tasks.png)

![INE lab topology](images/lab-topology.png)

```bash
nmap -sV -p 21,80,9100 demo1.ine.local demo2.ine.local demo3.ine.local
```

The third host accepts printer traffic on TCP 9100. The source uses a Telnet client as a terminal for the raw printer connection.

### 2. Inspect HTTP resources and method policy

Read the status line and Allow header for the root request. Compare path-specific methods with the approved web configuration, especially where upload storage and script execution overlap.

```bash
curl -i -X OPTIONS http://demo1.ine.local/
```

The source reports `GET`, `HEAD`, and `OPTIONS` at the site root. Method policy varies by path. Compare advertised methods with the site's approved configuration. The report records an exposed confidential PDF and a write-enabled location where uploaded content could execute. Audit write permissions and script execution settings together.

### 3. Compare FTP and HTTP permissions

Record separately whether the FTP identity could list the webroot and read the flagged file. Compare the HTTP response with the web server identity and permissions to account for the difference.

The second host accepted anonymous FTP access. The walkthrough could list the webroot flag via FTP, but the FTP identity could not read it. The same file was served over HTTP. Review both service accounts and their access to shared directories when assessing exposure.

### 4. Review printer macro and job exposure

Use printer inventory and authorized spool records to distinguish a retained macro from a retained job. Label each evidence item with its source even when the published flag values coincide.

The lab printer is a PJL honeypot. The source reports flags in stored macros and print jobs. For an authorized assessment, use print-server inventory and spool records to identify which clients can reach the printer and which jobs remain stored.

## Reported Flags

| Flag | Source location | Value |
| --- | --- | --- |
| 1 | Confidential HTTP PDF | `8665fe0507054ad31cb5d00b98b975dc` |
| 2 | First web server filesystem | `443417434100872fb991197016b2113f` |
| 3 | Second web server webroot | `69a2eb249d4da064bb58e2630b2ab0af` |
| 4 | Printer macro | `e208c2c53be07152b831a6f1bf3c0f56` |
| 5 | Print job | `8665fe0507054ad31cb5d00b98b975dc` |

The supplied solution reports the same value for Flags 1 and 5.

## Explain the results by service

1. For each host record the listener, tested resource, method or protocol, and result. Keep advertised HTTP methods separate from methods verified by configuration.
2. An FTP listing proves the directory entry was visible. It does not establish that the FTP account could read its bytes. Compare the filesystem ACL with the identities running FTP and HTTP.
3. Treat stored printer macros and print jobs as different data sources. Preserve their labels in evidence even when the source reports the same flag value elsewhere.

## Source Notes

Based on the provided INE screenshots and pasted solution. The entry records the exposures and reported flags, with read-only examples for service and HTTP method discovery. Operational exploitation, credential cracking, and printer data extraction steps were omitted.
