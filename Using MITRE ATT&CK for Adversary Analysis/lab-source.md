# Lab source notes

Condensed from the supplied solution and task screenshots.

- Open Navigator at `http://localhost:4200` on Ubuntu.
- Create an Enterprise Windows layer named **MyTTPs**, select the observed techniques, and assign score 1.
- Create Windows layers for **APT28** and **APT41**. Use the threat group selector, then score those layers 2 and 3 respectively.
- Combine the layers separately on Enterprise ATT&CK v17.1 with `a + b` and `a + c`. Import the MyTTPs gradient and use purple (`#922995`) for overlap scores 3 and 4.
- The solution reports greater overlap with APT41 and highlights Privilege Escalation, Credential Access, and Discovery for follow-up.
