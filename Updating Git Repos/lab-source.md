# Lab source notes

Condensed from walkthrough-2095.pdf. Credentials, unauthorized push and exploit procedures, payloads, and flag values were omitted.

- The calculator frontend ran on TCP 5000 and the Python API on TCP 8000.
- The API exposed Git configuration containing credentials for an authorized user.
- The repository history showed an input validation fix in API.py. The solution reports an unauthorized code change deployed automatically and subsequent root-level execution.
