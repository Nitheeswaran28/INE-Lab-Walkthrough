# Git Repo Mirroring

## 1. Lab Overview

Review how an exposed Git directory can disclose branch information, historical commits, application settings, and database files.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The exercise provides Kali and an Apache web server on TCP 80. The review below assumes an authorized local evidence copy.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Record web exposure] --> B[Review branches and author metadata]
    B --> C[Inspect history and stored artifacts]
    C --> D[Scope source and secret exposure]
```

## 4. Tools Used

The PDF used Git to inspect branches and history, file analysis utilities to identify stored artifacts, and SQLite to check the recovered database.

## 5. Task-by-Task Walkthrough

### T1. Identify the current branch

On the collected local copy, inspect HEAD and record the branch identifier. Resolve the branch to a commit if the reference is present and retain both values.

![INE lab questions](images/lab-questions.png)

```bash
git branch
```

The PDF reports three branches: `feature-request`, `refactoring`, and `master`. The active branch was **feature-request**.

### T2. Compare commit authors

Choose whether the count uses authors or committers and apply one rule throughout. Normalize documented aliases before reporting the number of people.

The PDF reports **five users with one commit each** in its all-branch review. Treat these as distinct identities in the commit metadata. Multiple identities can belong to the same person.

### T3. Review historical exposure

Record the original and amended commit IDs when available. Identify the revision and path for historical findings and mask any secret values in the review notes.

The PDF reports a flag in an amended commit message, a Django `SECRET_KEY` in historical settings, and a flag in a SQLite database. Record the affected artifact and commit context in the case. Keep sensitive values in restricted evidence storage.

### T4. Scope what was exposed

Track the historical configuration observation and the SQLite finding as separate artifacts. Compare the published files with the collection and document any evidence gaps.

Compare deployment contents and web access logs to determine which metadata and objects were accessible. Review what those objects contain and which credentials or data need remediation.

### Separate reachable and historical evidence

1. Read HEAD from the authorized local copy and check whether it is a branch reference or a direct commit ID.
2. Use a consistent identity field when counting contributors. Author and committer are separate Git roles, and the same person may appear under multiple aliases.
3. Record which local artifact supports each finding. An amended commit message, a historical secret, and a SQLite value are different evidence types and may have different exposure windows.

## 6. Key Concepts

- Git objects can preserve historical file contents and commit messages.
- Branches and refs help identify which snapshots are visible during a history review.
- A committed database may expose data alongside application source.

## 7. SOC / Real-World Relevance

Remove repository internals from deployed content and test file-level access controls. Review historical snapshots when determining whether an application secret needs rotation.

## 8. Quick Reference

| Lab question | Reported evidence |
| --- | --- |
| Current branch | `feature-request` |
| Commit authors | Five |
| Amended message | Historical commit object |
| Application secret | Historical Django settings |
| Database flag | SQLite artifact |

## 9. Common Mistakes & Troubleshooting

- **Counts differ by branch.** Record which refs the author count includes.
- **The current settings are clean.** Check historical snapshots before closing the exposure review.
- **A database file is recovered.** Work from an evidence copy and preserve the original.

## 10. Conclusion

The lab shows how repository exposure can disclose more than the current source tree.

Historical settings and stored databases can extend the impact of a deployment error.

[Source notes](lab-source.md)
