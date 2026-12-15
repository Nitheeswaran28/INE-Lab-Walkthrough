# T1168: Local Job Scheduling

## Lab Overview

Investigate how a user-owned cron job exposed files over HTTP after the user's SSH password changed. The title preserves the identifier shown in the INE lab.

![INE lab overview](images/lab-overview.png)

## Lab Environment

INE provides a Kali GUI and a Linux host at `demo.ine.local`. The supplied solution starts with a standard-user SSH session and confirms that cron is running. The lab's trigger changes the account password, restarts SSH, and places a flag in the user's home directory.

## Investigation Walkthrough

### 1. Establish the baseline

From an authorized shell, capture the current task list, current-user cron entries, and listening sockets before interpreting the reported change.

The source reports that SSH was reachable and cron was running before the trigger. From an authorized session, review the process tree, the current user's scheduled jobs, and listening TCP sockets.

```bash
ps -ef
crontab -l
ss -ltnp
```

For a system-wide investigation, use an authorized administrator session to inspect other users' crontabs and the system cron configuration. Ordinary users may have limited visibility into socket ownership.

### 2. Correlate the job with the listener

Compare the scheduled job's owner and interval with the Python process start time, working directory, and TCP 8000 listener. Use HTTP records where available to identify the files actually requested.

![INE lab objective](images/lab-scheduling-objective.png)

The source describes a user-owned cron entry that started a Python HTTP server serving the user's home directory. After SSH restarted, the source observed TCP port **8000** and retrieved the newly created flag over HTTP.

Compare the cron entry and scheduler logs with the Python process, the TCP listener, and any HTTP access records. Record the job owner, process working directory, and affected files to establish the scope of exposure.

### 3. Verify remediation

After approved cleanup, verify that both the scheduled entry and its listener are gone. Repeat the listener check after the job's next scheduled interval.

Preserve the scheduled entry and relevant logs before removing the unauthorized job and stopping its process through an approved response procedure. Check that the listener is gone and remains absent after the job's next scheduled interval. Review what files were served and whether any exposed credentials need rotation.

## Reported Flag

`79969e32981f722464fde4ce7f208883`

## Connect the scheduler to the network listener

1. Record the owner and cadence of the cron entry, then compare the first eligible run with the Python process start time. A scheduled entry alone does not prove it executed.
2. Use the listener's process ID and working directory to determine what directory was served. Compare HTTP records with the trigger timestamp to establish which files were actually requested.
3. Verify both cleanup outcomes separately. The scheduled job should be absent and the TCP listener should remain gone after the next scheduled interval.

## Read-only follow-up on the Linux host

Use `ps -o pid,ppid,user,lstart,args -p PID` with the listener PID from ss to capture context. On Linux, `readlink /proc/PID/cwd` can identify the working directory when your account has access.

Check the job owner and HTTP process owner independently. A similarly named Python process could belong to a legitimate service. Compare its start time and working directory before attributing it to the lab job.

## Source Notes

Based on the supplied INE walkthrough and screenshots. The lab entry uses read-only inspection commands and records the reported outcome. The task screenshot is cropped to the objective. The cron installation instructions were omitted.
