# Maintaining Access: Persistence Service

## Lab Overview

Investigate how a Windows service can relaunch an unauthorized executable after restart. The supplied demonstration begins with a vulnerable HTTP service and ends with a fresh remote session after reboot.

![INE lab overview](images/lab-overview.png)

## Lab Environment

INE provides a Kali GUI and a Windows target at `demo.ine.local`.

![INE lab tasks](images/lab-tasks.png)

## Investigation Walkthrough

### Identify the exposed service

```bash
nmap -sV -p 80 demo.ine.local
```

The walkthrough identifies Rejetto HTTP File Server 2.3 on TCP 80. Record the service and version as part of the exposure inventory.

![Port inventory from the lab recording](images/video-port-inventory.png)

### Review the service installation

The source reports initial administrator access followed by installation of a Windows service pointing to an unauthorized executable. On a Windows system under investigation, inventory service names, start modes, service accounts, and executable paths.

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, State, StartMode, StartName, PathName
```

Compare the inventory with the approved baseline. Review Service Control Manager event 7045 around the suspected installation time to corroborate the service name and image path.

### Correlate activity after reboot

The source reports a new privileged session after reboot. Compare reboot and service-start timestamps with process creation and outbound connection records. The source uses TCP 4444 for the callback. Correlate the destination and owning process as well as the port.

### Verify containment

Preserve the service configuration, executable metadata, and associated logs before remediation. After authorized cleanup, compare the service inventory and network activity against the baseline and confirm the unauthorized process and connection do not return after restart.

## Source Notes

The supplied walkthrough and video provide the reported observations. Sampled footage shows port inventory around 00:38, session activity before the reboot around 02:38, and renewed session activity around 03:08. The committed frame shows port inventory. The source recording and operational commands for exploitation, persistence installation, and session recovery are omitted.
