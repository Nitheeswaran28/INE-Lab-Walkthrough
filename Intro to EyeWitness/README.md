# Intro to EyeWitness

## 1. Lab Overview

Use EyeWitness to inventory two web applications. Capture screenshots, review the HTML report, and identify applications from page signatures.

![INE lab overview and scope](images/lab-overview.png)

## 2. Lab Environment

| System | Lab address pattern | Role |
| --- | --- | --- |
| Kali workstation | `192.X.Y.2` | Runs EyeWitness |
| First web host | `192.X.Y.3` | HTTP on TCP 8080 |
| Second web host | `192.X.Y.4` | HTTP on TCP 80 |

Use the addresses assigned to your lab. The screenshot identifies `192.X.Y.1` as the gateway and places it outside the exercise targets.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Identify the two lab endpoints] --> B[Capture a single web application]
    B --> C[Capture both from a URL list]
    C --> D[Review screenshots and signatures]
```

## 4. Tools Used

- **EyeWitness** captures web screenshots and generates an HTML report.
- **Nmap** supplied the port inventory described in the PDF.
- **Firefox** opens the generated report.

## 5. Task-by-Task Walkthrough

### T1. Confirm the lab addresses

```bash
ip a
```

Read the Kali address and use it to identify the two hosts from the lab's address pattern. The PDF reports port 8080 on the first host and ports 80 and 3306 on the second. EyeWitness focuses on the two web endpoints in this exercise.

### T2. Capture the first application

In the PDF's EyeWitness Python directory, replace `<FIRST_LAB_IP>` with the first host's address before running the command.

```bash
cd EyeWitness/Python/
./EyeWitness.py --single "<FIRST_LAB_IP>:8080"
```

The PDF reports a screenshot of the default **Apache Tomcat** page.

### T3. Capture both web applications

Create `urls.txt` with one web endpoint per line. Use the first lab host with port 8080, then the second lab host on its default HTTP port.

```bash
./EyeWitness.py -f urls.txt --web
```

The second site timed out in the PDF's first run. A longer timeout let EyeWitness capture it. To save the report in a known directory, the PDF gives this example.

```bash
./EyeWitness.py -f urls.txt --web --timeout 45 -d /tmp/ew-out
firefox /tmp/ew-out/report.html
```

### T4. Review the report and identify the second application

The PDF identifies the second application as **ATutor**. It lists three page signature strings: `ATutor`, `form_login_action`, and `/search.php`. Compare the screenshot and the signature match when recording the application. Any default-credential note in the report is a product hint. Verify deployment settings separately through an authorized configuration review.

### T5. Review the optional inventory features

The PDF shows that EyeWitness can import a pre-existing Nmap XML inventory. Use an XML file scoped to the two lab hosts.

```bash
./EyeWitness.py -x out.xml --web
```

The manual also demonstrates hostname resolution and reports `target-2` for the second host.

## 6. Key Concepts

- **Web screenshots** show what the browser rendered at a particular endpoint.
- **Page signatures** identify likely applications using recognizable content.
- **Timeouts** affect whether a slow page is captured. Review the report for missing endpoints.

## 7. SOC / Real-World Relevance

A screenshot report helps analysts review exposed web applications and spot default pages. Record the endpoint and report location so another analyst can verify the observation.

## 8. Quick Reference

| Option | Purpose |
| --- | --- |
| `--single` | Capture one web endpoint |
| `-f` | Read endpoints from a text file |
| `-x` | Read hosts from an Nmap XML file |
| `--timeout` | Increase the capture time limit |
| `-d` | Select the output directory |

## 9. Common Mistakes & Troubleshooting

- **The first endpoint fails.** Check the current lab address and include port 8080.
- **The second endpoint times out.** Retry with the 45-second timeout shown in the PDF.
- **The report is hard to find.** Check the output directory and open its `report.html`.

## 10. Conclusion

The lab uses EyeWitness to capture and inventory two web applications.

The report identifies a default Tomcat page and an ATutor application.

A longer timeout allows the second application to appear in the report.

[Source notes](lab-source.md)
