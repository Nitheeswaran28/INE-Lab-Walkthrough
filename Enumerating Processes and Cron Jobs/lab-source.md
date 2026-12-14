# Lab source notes

Condensed from the supplied solution. Exploitation and session-upgrade instructions were omitted.

- Nmap reported vsftpd 2.3.4 on TCP port 21 of the Linux lab host.
- The process listing included PIDs, and the exercise located the process named `vsftpd`.
- The notes report that the target lacked `crontab`. The cron example uses `ls -al /etc/cron*` on Kali.
