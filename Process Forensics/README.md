# Process Forensics

## 1. Lab Overview

Investigate an unfamiliar process on Ubuntu. Link a listening port to its process, inspect Linux process records, and recover a copy of the deleted executable for identification.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The lab provides an Ubuntu desktop and terminal. The example process ID is `501`. Use the PID from your own socket listing if it differs.

![INE lab environment and tools](images/lab-tasks.png)

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Find listening process] --> B[Inspect process metadata and sockets]
    B --> C[Recover and hash executable]
    C --> D[Compare local evidence with reputation results]
```

## 4. Tools Used

- **netstat** links listening sockets to processes.
- **ps** shows process ownership, start time, and arguments.
- **/proc** exposes process links, open descriptors, memory mappings, and stack information.
- **sha1sum** hashes the recovered sample for comparison.

## 5. Task-by-Task Walkthrough

The findings below come from the [original lab notes](lab-source.md).

### T1. Find the listening process

```bash
netstat -nalp
```

The notes show a process named `y9` listening on port `4444`, with PID `501`. Use the socket and PID as the starting point for the investigation.

### T2. Check the process path, owner, and start time

Substitute the PID you observed. These commands use the source's example PID.

```bash
ls -al /proc/501
ps -o pid,user,lstart,args -p 501
```

The notes show `cwd` pointing to `/tmp` and `exe` pointing to the deleted `/tmp/y9` file. The process ran as `root` and started near system boot. The start time gives you a window to investigate possible launch mechanisms.

### T3. Examine open descriptors, mappings, and the stack

```bash
ls -al /proc/501/fd
cat /proc/501/maps
cat /proc/501/stack
```

The lab notes report that standard input pointed to `/dev/null`, standard output and error shared a socket, and descriptor 3 pointed to a second socket. The memory map showed the deleted executable path. The stack contained an accept call consistent with waiting for an inbound connection.

### T4. Recover and hash the executable

While the process is still running, copy its executable through the `/proc` link. Inspect the recovered copy as evidence without launching it.

```bash
cp /proc/501/exe /tmp/recovered_bin
sha1sum /tmp/recovered_bin
```

The reported SHA-1 is `bcec308ee87e006cae02ce4eb423fd1882e04e79`. The lab notes report that several VirusTotal vendors flagged the sample. Together with the listener and process evidence, this supports the assessment of a suspected bind-shell backdoor.

## 6. Key Concepts

- **PID** identifies a running process. Verify the name and start time when returning to a PID later.
- **Deleted executable** means the original path was unlinked. A running process can still expose the referenced binary through `/proc/<PID>/exe`.
- **Hash reputation** adds context about a recovered file. Compare it with local process and network evidence.

## 7. SOC / Real-World Relevance

Record the listener, PID, owner, executable path, start time, and hash before containment changes the system. These details help other responders compare the finding across hosts and investigate how the process started.

## 8. Quick Command Cheat Sheet

```bash
netstat -nalp
ps -o pid,user,lstart,args -p 501
ls -al /proc/501/fd
sha1sum /tmp/recovered_bin
```

## 9. Common Mistakes & Troubleshooting

- **Process details are hidden.** Check whether the lab account has permission to inspect a root-owned process.
- **The PID or executable link disappeared.** Check whether the process exited and preserve the observations already collected.
- **A listener looks suspicious.** Verify the process owner, executable, sockets, and hash before deciding what the port represents.

## 10. Conclusion

The lab traces an unfamiliar listener to a root-owned process running from a deleted executable.

Process records and the recovered sample give independent evidence for triage.

The reported hash match supports further investigation of a suspected bind-shell backdoor.
