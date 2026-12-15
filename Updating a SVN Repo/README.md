# Updating a SVN Repo

## 1. Lab Overview

Edit a README in a Subversion working copy, commit the change, and verify the new revision in the repository history.

## 2. Lab Environment

The INE lab provides Kali and the `codebase` repository on an SVN server at TCP **3690**. Check out the assigned repository with the lab-provided account and enter the `codebase` working copy. The PDF records the initial checkout at revision **28**.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Check out the lab repository] --> B[Edit branch README]
    B --> C[Review status and commit]
    C --> D[Verify history and diff]
```

## 4. Tools Used

**Subversion** checks out files, records the change, and shows revision history. **Vim** edits the README in the lab example.

## 5. Task-by-Task Walkthrough

### T1. Find the branch README

Check working-copy status and confirm the branch URL before changing the README. Record the revision you started from.

![INE lab objective](images/lab-objective.png)

From the working-copy root, enter the branches directory and confirm the branch contents.

```bash
cd branches/
ls experimental-features/
```

### T2. Edit and commit the file

Review the README diff, then commit that path with a descriptive message. Capture the revision returned by the repository.

```bash
vim experimental-features/README.md
```

Add a line of text and save the file. Run `svn status` and confirm that the README appears with an `M` for modified. Commit only the intended file.

```bash
svn status
svn commit experimental-features/README.md -m "Updated README file"
```

### T3. Verify the server-side revision

Use the repository log and a revision-specific diff to confirm the branch path, author, message, and contents now stored on the server.

The PDF reports that a fresh checkout returned revision **29**. To reproduce the fresh-checkout check, use a separate working-copy directory so the original remains available. From the `codebase` root, review the history and compare the README at the two revisions.

```bash
svn log --verbose
svn diff branches/experimental-features/README.md -r28:29
```

The PDF reports revision `r29` under `admin` with the message `Updated README file`. In the diff, look for the added README text on lines beginning with `+`.

### Verify the revision on the server

1. Before editing, record the working-copy URL and branch path then check status for unrelated edits.
2. Review the README diff and commit only the intended path. Record the committed revision from the server response.
3. Confirm the revision log lists the expected author, message, and changed path. A clean local working copy helps verify there are no leftover changes, while the server log confirms publication.

## 6. Key Concepts

- A **working copy** contains local tracked files and SVN metadata.
- **Status** reports local changes waiting to be committed.
- A **revision** identifies a recorded repository state.

## 7. SOC / Real-World Relevance

For repository change review, compare the revision, author, changed path, and diff. The commit message supplies context, while the diff shows the actual file change.

## 8. Quick Reference

| Goal | SVN command |
| --- | --- |
| Review pending changes | `svn status` |
| Record a file change | `svn commit` with the file path |
| Verify author and changed paths | `svn log --verbose` |
| Compare revisions | `svn diff` with `-r28:29` |

## 9. Common Mistakes & Troubleshooting

- **No modification appears.** Confirm the editor saved the intended README.
- **The path is missing.** Check whether the command expects the `codebase` root or its `branches` directory.
- **Revision numbers differ.** Use the starting and committed revisions reported by your lab instance.

## 10. Conclusion

The lab demonstrates a scoped SVN commit to a branch README.

A fresh checkout, verbose history, and a revision diff verify the reported change.

[Source notes](lab-source.md)
