# Recovering Single Files via Subversion

## 1. Lab Overview

Inspect an exposed Subversion working copy and identify which project files the working-copy metadata could reveal.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The INE exercise provides Kali and an Apache server on TCP 80. The PDF reports that Apache exposed SVN working-copy files. The checks below use an authorized local copy of `wc.db`.

![INE lab questions](images/lab-questions.png)

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Review web exposure] --> B[Inspect local wc.db]
    B --> C[Identify repository root and tracked files]
    C --> D[Scope file and secret exposure]
```

## 4. Tools Used

The PDF uses Nmap and SVN scanners to identify the exposure. SQLite reads the collected SVN metadata.

## 5. Task-by-Task Walkthrough

### T1. Record the working-copy exposure

The PDF reports that Apache served SVN metadata, including `wc.db`. Review deployment contents and access logs to determine what the server made available.

### T2. Identify the repository root

Open the local metadata copy and inspect the repository table.

```bash
sqlite3 -readonly wc.db
```

```sql
SELECT root FROM REPOSITORY;
```

The PDF identifies the repository root domain as **`svn.evilcorp.com`**.

### T3. Identify the affected files

```sql
SELECT local_relpath, checksum FROM NODES;
```

The notes report a committed flag file, a Django `settings.py` containing a `SECRET_KEY`, and a project database named `db.sqlite3`. Compare the tracked paths and checksums against files already present in the evidence copy.

## 6. Key Concepts

- **wc.db** stores working-copy metadata in SQLite.
- **REPOSITORY** records repository identity and **NODES** records tracked paths and checksums.
- **Pristine copies** can retain file contents independently of what the application serves directly.

## 7. SOC / Real-World Relevance

Exclude SVN working-copy metadata from web deployments. Review Apache access logs and the exposed artifact inventory to assess whether application secrets or database content need incident follow-up.

## 8. Quick Reference

| Evidence | What it shows |
| --- | --- |
| `REPOSITORY.root` | Repository URL |
| `NODES.local_relpath` | Tracked file or directory |
| `NODES.checksum` | Checksum used to correlate file evidence |

## 9. Common Mistakes & Troubleshooting

- **Several rows share a path.** Review their metadata before attributing a checksum to a particular version.
- **A file is absent from the deployed application.** Check whether retained working-copy artifacts still contain it.
- **The database cannot be opened.** Verify the file path and confirm that the local evidence copy is a SQLite database.

## 10. Conclusion

The lab shows how SVN metadata can reveal repository identity and tracked files.

Working-copy artifacts can expose application settings and database content.

[Source notes](lab-source.md)
