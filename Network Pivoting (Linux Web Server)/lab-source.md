# Lab source notes

Condensed from the supplied solution. Credentials, operational exploitation and pivoting procedures, and flag values were omitted.

- The web host reported Apache 2.4.18, CMS Made Simple 2.2.9.1, and Finger on TCP 79.
- The solution reports access as www-data, credential exposure through config.php, and two network adapters on different subnets.
- The second host exposed MySQL on TCP 3306. The solution reports database access followed by host command execution associated with a user-defined function.
