# Lab source notes

Condensed from the supplied INE PDF, `walkthrough-524.pdf`. The password, flag value, credential-guessing command, and proxy pivot commands were omitted.

- The solution reports a weak password for the Squid `admin` account on port 3128.
- Apache was listening locally on TCP 1996.
- An authenticated request through Squid reached Apache and returned the lab flag.
