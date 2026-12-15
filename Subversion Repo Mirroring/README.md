# Subversion Repo Mirroring

## 1. Lab Overview

Investigate an Apache deployment that retained its SVN working-copy directory after the project files were removed. Review what the remaining metadata and cached file copies exposed.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The INE lab provides Kali and an Apache server on TCP 80. The checks below assume an authorized local evidence copy of the exposed SVN working-copy directory.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Record webroot exposure] --> B[Read local SVN metadata]
    B --> C[Compare tracked paths with retained copies]
    C --> D[Document affected files and secrets]
```

## 4. Tools Used

The PDF uses **Nmap** for service discovery and **SQLite** to inspect SVN metadata and the project database. **Subversion** provides a view of versioned content.

## 5. Task-by-Task Walkthrough

### T1. Identify what remained in the deployment

Inventory which files were removed during deployment and which SVN metadata remained. Note whether each item came from the webroot or the collected copy.

The PDF reports Apache on TCP 80 and an exposed `.svn` directory. Its `wc.db` stored working-copy metadata, while pristine copies retained tracked file content.

### T2. Verify the repository identity

Read the repository root referenced by the metadata and record its domain. Compare it with the deployed URL before reporting where the working copy originated.

![INE lab questions](images/lab-questions.png)

Open the local metadata database in read-only mode.

```bash
sqlite3 -readonly .svn/wc.db
```

```sql
SELECT root FROM REPOSITORY;
```

The PDF reports the repository domain **`svn-repo.evilcorp.com`**.

### T3. Scope the retained file contents

Compare the historical file references with the retained artifacts and identify the application database separately. Preserve the revision or artifact label alongside each reported finding.

```sql
SELECT local_relpath, checksum FROM NODES;
```

Compare the metadata with files in the authorized evidence copy. The PDF reports three findings: a committed flag file, a Django `SECRET_KEY` in `settings.py`, and another flag in `db.sqlite3`. Record which artifacts were present and keep sensitive values in restricted evidence.

### Scope the copied working-copy evidence

1. Keep the repository-root URL separate from the deployed web address. The first identifies where the working copy came from and the second identifies the exposure location.
2. Use a read-only copy of the SQLite metadata to compare file paths, revisions, and references. Preserve the deployed file and metadata as separate evidence artifacts.
3. After remediation, check that only deployable application files are published. Review logs and rotate sensitive values if the exposed snapshot contained them.

## 6. Key Concepts

- **wc.db** records working-copy paths and repository information.
- **Pristine copies** retain base contents used by Subversion.
- Removing application files from a webroot can leave working-copy metadata and cached contents behind.

## 7. SOC / Real-World Relevance

Review what the web server could serve and compare it with access logs. Scope the response to both metadata and retained project files, including any application secrets.

## 8. Quick Reference

| Evidence | What it shows |
| --- | --- |
| `REPOSITORY.root` | Repository URL |
| `NODES.local_relpath` | Tracked file path |
| `NODES.checksum` | Identifier for correlating retained content |

## 9. Common Mistakes & Troubleshooting

- **The application directory looks empty.** Check hidden deployment artifacts.
- **A tracked path is listed.** Confirm the corresponding file content is present before claiming exposure.
- **A database is recovered.** Inspect a copy and preserve the evidence original.

## 10. Conclusion

The retained SVN directory exposed repository identity and cached project content.

Reviewing both metadata and retained files helps establish what the deployment disclosed.

[Source notes](lab-source.md)
