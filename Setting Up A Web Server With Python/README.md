# Setting Up A Web Server With Python

## 1. Lab Overview

Start a simple HTTP server on Kali and use Firefox to verify that it serves files from the intended directory.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The lab provides a Kali desktop and a separate host at `demo.ine.local`. Run the server on Kali and open the **Kali IP address** in Firefox.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Choose the directory to serve] --> B[Start the Python HTTP server]
    B --> C[Verify the page in Firefox]
    C --> D[Stop the server]
```

## 4. Tools Used

- **Python** runs the HTTP server from the terminal.
- **Firefox** verifies that the server responds and shows the expected content.

## 5. Task-by-Task Walkthrough

### T1. Choose the directory

Create a dedicated directory containing a harmless fixture and confirm the working path. The directory you serve determines which files the server lists.

![INE lab environment and tools](images/lab-tasks.png)

Open a terminal in the directory containing the lab file you intend to serve. The server uses the current working directory, so check its contents before starting.

### T2. Start the web server

Start the server from that directory using the documented Python version. Confirm the listening address and port so the browser URL can be constructed accurately.

The supplied solution uses the Python 2 module `SimpleHTTPServer` on port 80.

```bash
python -m SimpleHTTPServer 80
```

Leave the terminal running while you verify access.

### T3. Verify the server in Firefox

Open the fixture in Firefox and compare the response body with its local contents. Check the terminal for the matching request and stop the server after the exercise.

Open `http://<KALI_IP>/`, replacing the placeholder with the address of your Kali instance. Check that the page shows the expected content. When you finish, press **Ctrl+C** in the server terminal.

### Verify what the test server is serving

1. Before starting the server, place a harmless test file in a dedicated directory and confirm the current path. A directory server otherwise exposes whatever it can read there.
2. Use a second terminal to request the test file and check its contents. A directory index confirms the listener is reachable while the file response confirms the intended document root.
3. If the request fails, check the bind address and port before changing firewall settings. Stop the server at the end and confirm the port is no longer listening.

## 6. Key Concepts

- The **working directory** determines which files the server can serve.
- The **listening port** is where the browser connects. HTTP uses port 80 when the URL omits it.

## 7. SOC / Real-World Relevance

When investigating a temporary HTTP server, compare the listening process, its working directory, and observed request paths. Together they show what was available and what clients requested.

## 8. Quick Reference

| Item | Lab value |
| --- | --- |
| Server | Python 2 `SimpleHTTPServer` |
| Port | TCP 80 |
| Browser address | `http://<KALI_IP>/` |

## 9. Common Mistakes & Troubleshooting

- **The module is missing.** Check whether `python` runs Python 2 in the lab.
- **The server cannot bind to port 80.** Check whether the port is already in use or the terminal lacks permission.
- **Firefox shows the wrong files.** Stop the server and restart it from the intended directory.

## 10. Conclusion

The lab starts an HTTP server from a chosen directory on Kali.

Firefox verifies that the server responds and shows the expected content.

Stopping the terminal process ends the temporary service.

[Source notes](lab-source.md)
