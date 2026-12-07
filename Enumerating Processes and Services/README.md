# Enumerating Processes and Services

## 1. Lab Overview

Inventory running processes, Windows services, and scheduled tasks. Use the process ID (PID) to connect a process with the services it hosts.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The lab provides a Kali desktop and a Windows host at `demo.ine.local`. The notes report Rejetto HTTP File Server 2.3 on TCP port 80. Run the inventory commands below in a Windows Command Prompt on the lab host.

![INE lab environment and objective](images/lab-tasks.png)

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[List running processes] --> B[Match service names to PIDs]
    B --> C[Review scheduled tasks]
```

## 4. Tools Used

- **Windows Command Prompt** runs the local inventory commands.
- **tasklist, net, and WMIC** provide process and service information.
- **schtasks** lists scheduled tasks.

## 5. Task-by-Task Walkthrough

### T1. List running processes and their services

```cmd
tasklist /SVC
```

Record the image name, PID, and service column. Find `explorer.exe` by name. Its PID can differ between sessions. A single service host process can list multiple services.

### T2. Compare service views

```cmd
net start
wmic service list brief
```

`net start` lists started services. The WMIC view in the lab shows service names, process IDs, and states. Match the PID with the `tasklist /SVC` output to see which process hosts the service.

### T3. Review scheduled tasks

```cmd
schtasks /query /fo LIST
```

Review the task names and status. A registered task can be idle when you collect the inventory. Use the task list alongside the process list to understand what the host is configured to run.

## 6. Key Concepts

- A **process** is a running program instance. Its PID identifies that instance at the time of collection.
- A **service** is managed by Windows and may share a host process with other services.
- A **scheduled task** is registered to run according to its configured trigger.

## 7. SOC / Real-World Relevance

Collect the process and service lists close together so the PID comparison is meaningful. Record the host and collection time to help another analyst compare the inventory with endpoint logs or a baseline.

## 8. Quick Command Cheat Sheet

```cmd
tasklist /SVC
net start
wmic service list brief
schtasks /query /fo LIST
```

## 9. Common Mistakes & Troubleshooting

- **The PID changed.** Refresh the process and service lists and match them again.
- **WMIC is unavailable.** Use the lab's other two commands to check running services and their process associations.
- **A task is listed but idle.** Review its status before tying it to current process activity.

## 10. Conclusion

The lab shows how to inventory running Windows processes and services.

PIDs link service records to process records.

The scheduled-task query adds context about what the host is configured to run.

[Source notes](lab-source.md)
