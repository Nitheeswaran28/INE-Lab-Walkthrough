# Lab source notes

Condensed from walkthrough-2148.pdf. The lab password was omitted. The walkthrough verifies a fresh checkout in a separate directory instead of deleting the original working copy.

- The source checks out codebase from SVN on TCP 3690 at revision 28.
- It modifies branches/experimental-features/README.md and uses the message Updated README file.
- A fresh checkout reports revision 29. The SVN log attributes the change to admin, and the diff from 28 to 29 shows the added lines.
