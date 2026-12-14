# Lab source notes

Condensed from walkthrough-2147.pdf. Remote file retrieval procedures, the application secret, and flag values were omitted.

- Apache exposed SVN working-copy metadata, including wc.db.
- The REPOSITORY table identified svn.evilcorp.com. The NODES table associated paths with checksums.
- The PDF reports exposure of a committed flag file, Django settings, and the project SQLite database.
