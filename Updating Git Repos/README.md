# Updating Git Repos

## 1. Lab Overview

Trace how exposed Git configuration led to a credential leak and an unauthorized API deployment.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The lab provides Kali and a server hosting a calculator frontend on TCP **5000** and its Python API on TCP **8000**. The Git server automatically deployed pushed changes to the API.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Review file exposure] --> B[Assess Git credential leak]
    B --> C[Correlate repository and deployment history]
    C --> D[Check runtime impact]
```

## 4. Tools Used

The source uses **Nmap** for service inventory, a **Git scanner** for exposure discovery, and **Git** for reviewing application history.

## 5. Task-by-Task Walkthrough

### T1. Identify the exposed application files

Review the accidentally published API and Git paths from authorized logs and the deployment artifact. Capture which files were reachable and redact secrets.

![INE flag prompts](images/lab-questions.png)

The PDF reports that a file-serving route on port 8000 exposed application files and Git metadata. The exposed Git configuration contained credentials for an authorized repository user. Review application access logs to establish which resources were served and when.

### T2. Review the security fix in local history

Compare the local security-fix commit with the earlier revision. Record what access check changed and confirm the expected route behavior using approved tests.

On an authorized local copy of the application repository, review the history and the comparison cited in the PDF.

```bash
git log
git diff 4bcfb590014321deb984237da2a319206975170f
```

The comparison is against the current working tree. The PDF used it to examine changes to input checks in `API.py` before Python's `eval` call.

### T3. Correlate the unauthorized deployment

Match the deployed revision to the Git audit trail and deployment job. Verify that affected credentials were revoked and that the approved revision is serving.

The solution reports that an unauthorized change reached the running API through automatic deployment and that the resulting API behavior led to root-level command execution. Compare Git server authentication logs, pushed commit IDs, deployment records, and runtime process events to verify the sequence.

### Trace the change from Git to deployment

1. Record the commit ID, actor, and time from authorized Git audit records and compare them with the deploy job's revision and timestamps.
2. Review both repository access and the API path that exposed configuration. Closing the API exposure and revoking the affected credentials address different parts of the incident.
3. After remediation, validate that the deployment references the approved revision and that the exposed path no longer returns repository internals.

## 6. Key Concepts

- **Git configuration exposure** can leak repository credentials.
- **Commit author metadata** and the identity that authenticated a push are separate evidence.
- **Automatic deployment** can carry an unauthorized change into the running service if repository and deployment controls allow it.

## 7. SOC / Real-World Relevance

Trace the deployed revision back to a push and review who authorized it. Check which application files the API can serve and use deployment records to identify the affected runtime.

## 8. Quick Reference

| Finding | Evidence to review |
| --- | --- |
| Exposed Git configuration | API access logs and deployment contents |
| Unauthorized push | Git server authentication and ref updates |
| Deployed code change | Deployment revision and approved baseline |
| Runtime impact | API requests and host process records |

## 9. Common Mistakes & Troubleshooting

- **A commit names an authorized author.** Verify the authenticated push identity separately.
- **A commit exists in Git.** Review deployment records to determine whether it reached the API.
- **The local diff differs from the PDF.** Confirm the checked-out revision and working tree state.

## 10. Conclusion

The lab links exposed repository credentials to an unauthorized API deployment.

Git, deployment, and runtime records help establish where the change went and what it affected.

[Source notes](lab-source.md)
