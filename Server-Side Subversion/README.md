# Server-Side Subversion

## 1. Lab Overview

Investigate an SVN repository root published under an Apache webroot. Compare the SVN access policy with the files the web server exposed.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The lab provides Kali and an Apache host. The PDF identifies `portal-code` as the exposed repository root. The checks below assume an authorized local evidence copy.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Review web exposure] --> B[Inspect SVN access settings]
    B --> C[Review revision history]
    C --> D[Document affected credentials and files]
```

## 4. Tools Used

The PDF uses Firefox and Nikto to identify web exposure. Subversion and SQLite provide local history and database views.

## 5. Task-by-Task Walkthrough

### T1. Identify what Apache exposed

Compare the webroot layout with the repository layout to determine which SVN artifacts were reachable. Record the publish path and server configuration evidence.

![INE lab questions](images/lab-questions.png)

The PDF reports that `robots.txt` named the repository directory and that Apache allowed directory listing. The repository root included server configuration and a password file containing five account entries, including `john`.

### T2. Compare SVN and HTTP access

Assess anonymous SVN access against the server's SVN configuration. Then check the HTTP publication separately because webroot access follows its own authorization rules.

The local configuration reported `anon-access = none`, so anonymous access through svnserve was disabled. Apache separately served repository files. For a defensive review, verify both sets of access controls.

### T3. Review the working-copy history

Record the reported current revision and associate each flag or database observation with the source artifact. Mask password values in the investigation copy.

From an authorized local working copy, inspect the revision log and changed paths.

```bash
svn log
svn log --verbose
```

The PDF reports current revision **4**. The standalone flag file was present at **r3** and deleted at **r4**. A SQLite database at **r1** contained the lab table before it was removed at **r2**.

### Compare access paths

1. Identify whether the web server exposes a repository backing directory, a working copy, or an export. Each contains different artifacts and implies a different exposure scope.
2. Compare the SVN anonymous-access setting with what the web service actually served. These controls are independent when a second service publishes repository files.
3. Record the revision identifier and source of each finding. Review the affected virtual host and invalidate any credentials that were reachable through the exposure.

## 6. Key Concepts

- A rule in `robots.txt` guides crawlers. The web server controls access.
- SVN authentication and Apache file access are separate controls.
- Earlier SVN revisions can retain files or data removed from later revisions.

## 7. SOC / Real-World Relevance

Check what Apache served and review access logs for downloads. Scope the investigation to repository configuration, historical files, and credentials that may have been exposed.

## 8. Quick Reference

| Question | PDF finding |
| --- | --- |
| Anonymous SVN access | No |
| Current revision | 4 |
| Standalone file | Present at r3, deleted at r4 |
| SQLite artifact | Present at r1, removed at r2 |

## 9. Common Mistakes & Troubleshooting

- **SVN denies anonymous access.** Review access to the same files through Apache.
- **The current checkout lacks a file.** Check changed paths in the revision log.
- **A credential was exposed.** Review its scope and coordinate rotation with the service owner.

## 10. Conclusion

The lab shows how publishing an SVN repository root can expose credentials and revision history.

Checking SVN and HTTP controls separately helps identify the full impact.

[Source notes](lab-source.md)
