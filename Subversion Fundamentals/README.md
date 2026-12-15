# Subversion Fundamentals

## 1. Lab Overview

Inspect an SVN working copy and use revision history to understand what the repository retained.

## 2. Lab Environment

The lab provides a Kali terminal and an SVN server hosting `codebase` on TCP 3690. Run the checks below from an authorized lab working copy.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Inspect working copy] --> B[Review revisions and authors]
    B --> C[Compare historical paths and files]
    C --> D[Record exposure findings]
```

## 4. Tools Used

**Subversion** shows working-copy metadata and revision history. **SQLite** was used in the supplied solution to inspect a historical database.

## 5. Task-by-Task Walkthrough

### T1. Identify the repository and revision

Use repository information from the authorized working copy to record project URL, repository UUID, and revision. Verify which path the revision applies to.

![INE lab questions](images/lab-questions.png)

```bash
svn info
```

The PDF reports repository UUID `9fcbe1c7-c821-4f74-887b-fec30a21afbf` and revision **28**.

### T2. Review authors and historical paths

Read the log for the project path and count distinct revision entries before grouping by author. A repository-wide revision number may include unrelated projects.

```bash
svn log
svn log --verbose
```

The PDF reports **28 revisions**, with **admin** authoring the most. The verbose log shows historical branch paths `experimental-features`, `experimental_changes`, and `secret_refactoring`, plus the tag `release-1.0`.

### T3. Trace exposure in historical revisions

Record path and revision for historical findings and the application database as a distinct evidence source. Keep sensitive key values out of the evidence summary.

The PDF reports that a Django setting in `settings.py` was added in revision **3** and removed on `secret_refactoring` in revision **6**. The SQLite database at revision **1** still had the lab table that was removed in revision **2**. Record the file, revision, and exposure type in the review.

### Make revision counts reproducible

1. Record the repository UUID and checkout URL from svn info. The UUID identifies the repository even if the URL later changes.
2. Use revision history for the project path to count entries and group by author. The highest repository revision can include changes elsewhere and can differ from the project count.
3. For historical findings, record the revision and path beside each result. Treat the application SQLite flag as a separate artifact from version-control history.

## 6. Key Concepts

- A **repository UUID** identifies the repository. A **revision number** identifies a point in its history.
- **Verbose logs** list changed paths. They can show paths absent from the current working copy.
- Earlier revisions may retain sensitive data after it is removed from later versions.

## 7. SOC / Real-World Relevance

When reviewing a repository leak, include historical revisions and backups in the scope. Record where affected settings and database files appeared so responders can assess who had access.

## 8. Quick Reference

| Question | Evidence |
| --- | --- |
| Repository ID and revision | `svn info` |
| Revision count and authors | `svn log` |
| Branches, tags, and changed files | `svn log --verbose` |

## 9. Common Mistakes & Troubleshooting

- **The revision number differs.** Check the repository URL and working-copy revision.
- **A historical branch is missing locally.** Check changed paths in the verbose log.
- **A setting is absent from the current file.** Compare the relevant historical revisions.

## 10. Conclusion

The lab uses SVN metadata to identify a repository, its revisions, and its contributors.

Historical settings and database versions show why exposure reviews need to include repository history.

[Source notes](lab-source.md)
