# Lab source notes

Condensed from the supplied solution. Credentials, shell escape, loader abuse, chroot escape procedures, and flag values were omitted.

- The first host provided SSH with a restricted shell. The notes report an editor bypass and then root access through unsafe sudo delegation.
- The second host provided a web terminal on TCP 31331. The notes report access beyond its initial chroot filesystem view.
