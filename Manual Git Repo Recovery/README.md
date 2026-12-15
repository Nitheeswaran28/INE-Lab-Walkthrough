# Manual Git Repo Recovery

## 1. Lab Overview

Investigate Git metadata exposed by an Apache deployment. The lab shows how a branch reference, reflogs, and Git objects can reveal repository history even when the server denies directory listings.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The lab provides a Kali workstation and an Apache server. Inspect repository metadata from an authorized local evidence copy in the steps below.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Review deployment exposure] --> B[Read HEAD and reflogs]
    B --> C[Review available commit and tree evidence]
    C --> D[Assess exposure and verify access controls]
```

## 4. Tools Used

The PDF reports using Nmap and Nikto to identify Apache and the Git exposure. Local Git commands help interpret the recovered metadata and objects.

## 5. Task-by-Task Walkthrough

### T1. Record the exposure

From an administrator-owned copy or server logs, identify what Git metadata was reachable over HTTP. Directory-listing settings and direct access to known files should be checked separately.

The PDF reports that Apache denied the `.git` directory listing while serving individual repository files. Compare deployment contents and server access records to determine which Git metadata was exposed.

### T2. Identify the branch in HEAD

Read whether HEAD is symbolic. If it points to refs/heads, record the branch and check whether that reference exists in the collected copy.

![INE lab questions](images/lab-questions.png)

From an authorized local evidence copy, inspect the HEAD file.

```bash
cat .git/HEAD
```

The PDF reports `refs/heads/feature-request`, so the current branch was **feature-request**.

### T3. Review the amended commit and branch evidence

Use the collected reflog or commit records to associate an amended entry with its prior commit. Treat the flag branch as verified only where a reference or captured source identifies it.

Review the locally collected reflogs.

```bash
cat .git/logs/HEAD
cat .git/logs/refs/heads/master
```

The PDF reports that an older commit message contained a flag and that the master reflog revealed a branch beginning with `flag_`. A reflog can retain object IDs and action messages after a reference moves. A referenced commit can be inspected if its object is available in the evidence copy.

### T4. Assess the available history

List which refs, objects, and history are available in the evidence. If an object is missing, record a collection gap without asserting that it never existed.

```bash
git log
git status
```

The PDF reports that a local reconstruction eventually displayed history and recovered Django application files. Missing refs or objects limited what Git could display during the intermediate checks. Record which commits, trees, and files were present in the evidence.

### Document gaps in the recovered history

1. In a collected local copy, resolve HEAD to its reference when it is symbolic. If the reference is missing from the copy, report that it could not be confirmed.
2. Compare recovered commit IDs and their parent IDs before drawing conclusions about an amend. A missing parent in a partial copy is a collection gap.
3. Record the source of each branch name and distinguish a branch reference from text mentioned in a commit message.

## 6. Key Concepts

- **HEAD** can name the checked-out branch.
- **Reflogs** record local reference movements and can retain evidence of amended commits.
- **Git objects** represent commits, directory trees, and file contents. A missing object can limit what a local reconstruction shows.

## 7. SOC / Real-World Relevance

Exclude Git metadata from deployment artifacts and verify server rules for both directories and individual files. Use access logs to scope exposure and review the affected history for secrets.

## 8. Quick Reference

| Evidence | What it shows |
| --- | --- |
| `.git/HEAD` | Checked-out branch reference |
| HEAD reflog | Reference movements and prior commit IDs |
| Branch reflog | Historical actions that can mention other refs |
| Commit, tree, and blob objects | History, file layout, and contents |

## 9. Common Mistakes & Troubleshooting

- **The directory listing returns Forbidden.** Verify file-level protection separately.
- **Current history lacks the amended message.** Check whether the local evidence includes reflogs and older objects.
- **Git reports missing objects.** Record the gaps and use approved backups or snapshots to validate completeness.

## 10. Conclusion

The lab illustrates how individual Git metadata files can expose history.

HEAD revealed the active branch, and reflogs supplied clues about earlier commits and another branch.

The findings help scope what an exposed deployment could reveal.

[Source notes](lab-source.md)
