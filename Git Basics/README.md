# Git Basics

## 1. Lab Overview

Inspect an existing Git repository, identify its branches and remotes, and see what happens when you check out a commit directly.

![INE lab overview](images/lab-overview.png)

## 2. Lab Environment

The Ubuntu lab provides a repository at `/root/codebase`. Start from `/root` for the commands in the supplied PDF.

## 3. Workflow Diagram

```mermaid
flowchart LR
    A[Inspect repository files] --> B[Identify branch and HEAD]
    B --> C[Review history and check out a commit]
    C --> D[Return to a branch and inspect remotes]
```

## 4. Tools Used

**Git** inspects repository state and history. The Ubuntu shell and **ls** display the repository directory and its hidden entries.

## 5. Task-by-Task Walkthrough

### T1. Find the Git metadata

Run git status in the provided codebase and use git rev-parse --show-toplevel to confirm which directory is the working tree. Compare it with the location of Git metadata.

```bash
cd codebase
ls -al
```

Look for the `.git` directory, which stores Git metadata for the project.

### T2. Identify the active branch

Use git symbolic-ref --short HEAD to read the branch when HEAD is symbolic. Compare it with git rev-parse HEAD to see the branch name and checked-out commit as separate values.

```bash
git branch
git status
cat .git/HEAD
```

The PDF reports four local branches: `feature-request`, `master`, `refactoring`, and `testing`. The initial branch is `feature-request`. Look for the asterisk in the branch list and confirm the branch in the status output.

### T3. Inspect history and detached HEAD

Capture the starting branch before inspecting another revision. Compare status before and after the checkout and return to the recorded branch when done.

```bash
git log
git checkout testing
git branch
git log
```

Compare the history before and after switching to `testing`. With a clean lab working tree, check out the example commit from the PDF.

```bash
git checkout 5da55c93e2feccc21d6abab5ced2cb61df7cdcd3
git status
git checkout master
```

The direct checkout puts HEAD at the specified commit. Check the status before returning to `master`.

### T4. Inspect remotes

Use git remote -v to compare fetch and push destinations. If the repository has no configured remote, record that finding without adding one for this inspection.

```bash
git remote
git remote -v
```

The PDF reports two remote labels, `feature-request` and `origin`, which point to different GitHub URLs. A branch and a remote can share a label.

### Observe the difference between HEAD and a branch

1. Record git status and git log before switching revisions. The current branch points to a commit, while HEAD describes what is checked out.
2. When inspecting a detached commit, compare git status and git rev-parse HEAD. The checkout is still at a valid commit even though there is no active branch name.
3. Return to the original branch and use git remote -v to examine configured URLs. Fetch and push URLs can differ, and viewing them does not contact the remote.

## 6. Key Concepts

- A **branch** is a name that points to a commit and advances as new commits are made on it.
- **HEAD** identifies what is checked out. In detached HEAD state, it points directly to a commit.
- A **remote** is a named reference to another repository.

## 7. SOC / Real-World Relevance

When reviewing repository history, record the checkout and remote URLs so another analyst can identify the exact snapshot and its configured sources.

## 8. Quick Reference

| Goal | Command |
| --- | --- |
| Check current state | `git status` |
| List local branches | `git branch` |
| Read commit history | `git log` |
| Check remote URLs | `git remote -v` |

## 9. Common Mistakes & Troubleshooting

- **The branch list fails.** Confirm you are inside the lab's `codebase` directory.
- **Checkout warns about local changes.** Inspect the working tree before switching.
- **HEAD is detached.** Return to the lab's `master` branch after inspecting the commit.

## 10. Conclusion

The lab shows how to inspect branches, commit history, and remotes.

Checking out a commit directly demonstrates detached HEAD.

Returning to a branch restores the normal branch checkout.

[Source notes](lab-source.md)
