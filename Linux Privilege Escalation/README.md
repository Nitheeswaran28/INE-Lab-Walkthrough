# Linux Privilege Escalation

## 1. Lab Overview

Review two Linux privilege-boundary failures. One host combines a restricted SSH shell with unsafe sudo delegation. The other runs a web terminal inside a chroot.

![INE lab title and overview](images/lab-overview.png)

## 2. Lab Environment

| Host | Reported service |
| --- | --- |
| `server.ine.local` | SSH with a restricted shell for the lab account |
| `server2.ine.local` | Web terminal on TCP 31331 with limited filesystem visibility |

The overview screenshot describes unrelated services. The walkthrough follows the supplied tasks and solution, which identify these two Linux hosts.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Identify entry points] --> B[Review SSH and sudo boundaries]
    A --> C[Review web terminal and chroot boundaries]
    B --> D[Record impact and validation evidence]
    C --> D
```

## 4. Tools Used

Nmap supplied the port observations. The lab used SSH and a browser to access the two interfaces. Sudo policy output supplied evidence about delegated privileges.

## 5. Task-by-Task Walkthrough

### T1. Review restricted SSH access

Record the account and how the restricted SSH session limits available commands. Inspect the approved shell configuration for programs that can run subprocesses.

The notes report that the lab account could sign in over SSH. Common commands were unavailable, and the shell used a limited command directory. The solution reports that an editor undermined the intended restriction. Review the allowed programs and any user-writable configuration they load.

### T2. Audit privilege delegation

Read the delegated command, run-as user, and environment settings together. Identify which privileges are granted and which account receives them before evaluating impact.

The supplied sudo listing reportedly allowed passwordless execution of Apache as root and permitted a dynamic-loader environment setting. The solution reports that these privileges led to root access. Review the executable, run-as identity, environment policy, and corresponding sudo records. Check whether each permission is needed by the account.

### T3. Assess web terminal isolation

On the web-terminal host, compare process identity, inherited capabilities, and filesystem scope. Treat a chroot as a filesystem boundary whose effectiveness depends on the process privileges and supporting isolation.

The notes identify a web terminal on TCP 31331. Its initial process had a restricted filesystem view. The solution reports that the terminal later accessed files beyond that boundary. Review the service account, process capabilities, and filesystem isolation settings, then verify that the terminal can reach only the intended paths.

### Describe the failed boundaries

1. For the restricted SSH account, verify which commands and configuration files affect the session. A small PATH can restrict discovery while still leaving capabilities in allowed programs.
2. Review the sudo rule's run-as identity, permitted environment, and binary together. Any one field can look ordinary when viewed in isolation.
3. For the web terminal, compare its process identity, capabilities, and filesystem confinement. Document which control was expected to contain it and what host-side evidence contradicts that expectation.

## 6. Key Concepts

- **Restricted shells** limit interactive behavior. Review the capabilities of every allowed program.
- **Sudo delegation** controls which program can run, under whose identity, and with which environment.
- **Chroot** changes how a process resolves filesystem paths. The service's privileges and isolation configuration affect the strength of the boundary.

## 7. SOC / Real-World Relevance

Compare SSH and web access records with sudo and process telemetry. Keep evidence from each host separate and document which access boundaries failed.

## 8. Quick Reference

| Host | Evidence to review |
| --- | --- |
| First Linux server | Shell allowlist, editor configuration, and sudo policy |
| Second Linux server | Web terminal identity, capabilities, and filesystem scope |

## 9. Common Mistakes & Troubleshooting

- **Common commands fail.** Review the shell configuration and allowed programs to understand the restriction.
- **Sudo lists one executable.** Check the environment and run-as settings as part of the same rule.
- **The web terminal shows limited files.** Verify the effective isolation and process privileges.

## 10. Conclusion

The first host illustrates the risks of combining a restricted shell with broad privilege delegation.

The second shows why a web terminal's filesystem boundary needs validation.

Separate host evidence helps responders scope each failure.

[Source notes](lab-source.md)
