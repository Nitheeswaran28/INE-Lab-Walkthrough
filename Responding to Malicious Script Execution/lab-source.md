# Lab source notes

Condensed from the supplied solution. The injection command and direct link to its implementation were omitted.

1. Security logon events identify the Kali source machine and the `itstaff` account.
2. Sysmon Process Create at February 13, 2024, 10:57:04 AM associates `whoami /priv` with `wsmprovhost.exe`.
3. Another Sysmon record shows a remote thread from `wsmprovhost.exe` into `lsass.exe`.
4. Windows PowerShell Event ID 800 provides pipeline evidence associated with reflective PE injection. The solution identifies `Mimikatz.ps1` as the script loaded in memory through WinRM.
