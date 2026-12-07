# Lab source notes

Condensed from the supplied INE PDF, `walkthrough-2115.pdf`.

- The source maps the two web hosts to TCP 8080 and TCP 80. TCP 3306 also appeared on the second host.
- The first capture showed Apache Tomcat. The second site timed out initially and appeared after the timeout was raised to 45 seconds.
- EyeWitness identified the second application as ATutor using page signature matches. The PDF reports that reverse resolution returned `target-2`.
- The PDF demonstrates single-endpoint capture, URL-list input, XML import, and HTML report output.
