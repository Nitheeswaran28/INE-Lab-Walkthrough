# Recovering Single Files via Subversion

## 1. Lab Overview

Inspect an exposed Subversion working copy and identify which project files the working-copy metadata could reveal.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The INE exercise provides Kali and an Apache server on TCP 80. The PDF reports that Apache exposed SVN working-copy files. The checks below use an authorized local copy of `wc.db`.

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

On an authorized copy, locate the deployed working-copy metadata and record the web location where exposure was reported. Keep that deployment location distinct from the SVN origin.

The PDF reports that Apache served SVN metadata, including `wc.db`. Review deployment contents and access logs to determine what the server made available.

### T2. Identify the repository root

Use the collected repository-root field to identify the referenced domain. Note which metadata record supplied it and associate it with the relevant working copy.

![INE lab questions](images/lab-questions.png)

Open the local metadata copy and inspect the repository table.

```bash
sqlite3 -readonly wc.db
```

```sql
SELECT root FROM REPOSITORY;
```

The PDF identifies the repository root domain as **`svn.evilcorp.com`**.

### T3. Identify the affected files

Map each reported finding to an affected path or application database artifact and note the revision when present. Inspect collected databases in read-only mode.

```sql
SELECT local_relpath, checksum FROM NODES;
```

The notes report a committed flag file, a Django `settings.py` containing a `SECRET_KEY`, and a project database named `db.sqlite3`. Compare the tracked paths and checksums against files already present in the evidence copy.

### Validate the origin of a recovered file

1. Record the repository root and repository-relative path before examining a collected copy. These fields distinguish similarly named files from separate projects.
2. Compare the revision and checksum reference in the metadata with the retained copy. Analyze the application SQLite database separately from the SVN metadata database.
3. Document which result is a committed file observation and which comes from a database row. The two have different provenance.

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
