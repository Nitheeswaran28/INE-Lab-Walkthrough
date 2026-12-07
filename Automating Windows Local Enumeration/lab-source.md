# Lab source notes

Selected observations from the supplied solution. Credentials, remote-access steps, post-exploitation commands, and tool-transfer instructions were removed.

- the Nmap scan reveals that the WinRM port is open on the target system
- this module will enumerate the privileges of the current user you have access to on the target system and will provide you with useful information like whether the user is admin and whether UAC is enabled or disabled.
- this module will enumerate a list of current and previous logged-on users as well as the respective SIDs of the user accounts.
- the module tells us that the target system is a virtual machine running on the Xen hypervisor.
- the module reveals that the target system is not part of a Windows domain.
- the module enumerates a list of installed patches and updates with their respective HotFixIDs and when they were installed.
- the jaws-enum.ps1 script will run and save the results into a file called JAWS-Enum.txt.
