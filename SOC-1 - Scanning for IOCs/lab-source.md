Step 1: On the victim Windows machine, open PowerShell and navigate to the loki directory located on the Desktop.

Use the --help flag to review the available options and confirm the tool is functioning correctly.

Commands:

cd Desktop\loki
.\loki.exe --help
Content Image

Step 2: Now, run the following command to scan all the local hard drives.

Command:

.\loki.exe --allhds
This may take approximately 2-3 minutes to display the results. You may stop the scan once the following output is observed:

Content Image

Let’s review the alerts and warnings one by one.

Content Image

Summary:

A suspicious executable file (haha.exe) was found in C:\ProgramData, a location where legitimate programs rarely run from.

The file has a very high risk score (415), indicating strong malicious indicators.

It matches a YARA rule for Mimikatz, a well-known credential‑stealing and post‑exploitation tool.

File timestamps show it was modified and accessed on December 2, 2025.

Hashes (MD5, SHA1, SHA256) are provided for identification and threat intelligence correlation.

Binary patterns inside the file match known Mimikatz x64 signatures.

To cross‑verify, copy the MD5 hash shown in the results and check it against a threat intelligence database such as VirusTotal. On your local machine, navigate to the following URL and search using the MD5 hash:

URL: https://www.virustotal.com/gui/home/search

Content Image

The file is confirmed to be Mimikatz, disguised as haha.exe.

Let's review the next alert.

Content Image

Summary:

A suspicious executable (winfix.exe) was found in the Administrator's Startup folder, which means it is configured to run automatically at user logon.

The file has an elevated risk score (130), indicating notable malicious indicators.

It matches a YARA rule for Metasploit payloads, commonly associated with exploitation frameworks and post‑compromise activity.

File timestamps show it was modified and accessed on December 2, 2025.

The filename and location strongly indicate persistence behavior, ensuring continued execution after reboots.

Since we have the MD5 hash for this file, let's check it against VirusTotal.

Content Image

No results were returned, likely because the file is either new or not widely reported yet.

Since this is a suspected Metasploit payload located in the startup folder to ensure persistence after system reboots, let’s check whether there is an active network connection associated with it.

In the loki directory, there should be a file containing the scan results. Review this file and look for any processes associated with the winfix.exe executable.

Content Image

Content Image

A process, winfix.exe (PID 4500), located in the Administrator's Startup folder, was detected by LOKI’s ProcessScan module as listening on IP 0.0.0.0 and port 4444. This behavior is consistent with a suspected Metasploit payload, as it indicates a potentially malicious process waiting for incoming connections, typical of a bind shell.

Moving on to the next warning.

Content Image

Summary:

A registry hive file was found in C:\Users\Public with a random-looking filename, which is unusual for legitimate registry backups.

The file matches a YARA rule for a SAM hive backup, indicating it is a copy of the Windows Security Account Manager (SAM) database.

The SAM hive contains local user account information and password hashes, making it highly sensitive.

The observed date is the same as the ones noted previously, i.e., December 2, 2025.

Proceeding to the next alert.

Content Image

Summary:

A PowerShell script (Disable.ps1) was found directly in the C:\Windows directory, which is an unusual and suspicious location for scripts.

The file has a high risk score (100) due to strong indicator matches.

Detection flags indicate script-based activity placed in a system folder, a common technique used to evade user notice and gain elevated execution context.

The observed date is the same as the ones noted previously, i.e., December 2, 2025.

While no specific malware family is identified, the name “Disable.ps1” suggests it may be intended to disable security features or system protections.

Let's try to check it against VirusTotal.

Content Image

Looks like it is a well known PowerShell script designed to disable various Windows security features and perform self-replication and self-destruction.

Let's document our findings in TheHive.

Step 3: Switch to TheHive tab. Open Firefox and navigate to http://localhost:9000. Log in using the following credentials:
Username: [redacted]
Password: [redacted]

Content Image

Step 4: Click on Create case > Empty case.

Content Image

Fill in the details.

Title: Multiple Malicious Artifacts Detected via LOKI Indicating Post-Compromise Activity

Date: Current date and time.

Severity: Critical

TLP: TLP:Amber (Indicates limited sharing; can be shared within your organization and with its clients on a need-to-know basis.)

PAP: PAP:AMBER (Indicates that only passive checks are allowed. You can query third-party services (WHOIS, VirusTotal, etc.). You can set up honeypots to monitor traffic, but no direct interaction with the target.)

Tags: mimikatz, persistence, backdoor, startup-folder, sam-hive, loki

Description: Multiple high-risk artifacts were identified on a Windows system during a host-based scan using the LOKI IOC scanner. The findings include suspicious executables located in uncommon directories, indicators associated with credential access activity, persistence mechanisms configured to survive reboots, and evidence of a process listening for incoming connections. Additional artifacts suggest sensitive system data was accessed and that security-related settings may have been targeted.

Skip the "Tasks" for now and click Confirm. Your case will be created.

Content Image

Content Image

Step 5: Next, go to Observables and click the "+" button to add a new observable.

Content Image

Fill in the details.

1. Suspicious Executable – Credential Theft Tool

Type: filename
Value: C:\ProgramData\haha.exe
TLP: TLP:Amber
PAP: PAP:Amber
Is IOC: yes (matches known credential theft tooling)
Has been sighted: yes
Sighted at: 02/12/2025 @ 05:59:02
Ignore Similarity: no
Tags: malware, mimikatz, post-compromise
Description: Executable identified in an uncommon directory with a very high risk score. Matches YARA signatures associated with Mimikatz, indicating potential post-exploitation activity.
Content Image

Next, click "Save and add another".

2. File Hash – haha.exe (MD5)

Type: hash
Value: 29efd64dd3c7fe1e2b022b7ad73a1ba5
TLP: TLP:Amber
PAP: PAP:Amber
Is IOC: yes (confirmed malicious via threat intelligence)
Has been sighted: yes
Sighted at: 02/12/2025 @ 05:59:02
Ignore Similarity: no
Tags: hash, mimikatz, malware
Description: MD5 hash associated with haha.exe. Cross-referenced with threat intelligence sources and confirmed to be linked to Mimikatz-related activity.
Content Image

Similarly, add the other observables:

3. Persistent Startup Executable

Type: filename
Value: C:\Users\Administrator\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\winfix.exe
TLP: TLP:Amber
PAP: PAP:Amber
Is IOC: yes (persistence mechanism)
Has been sighted: yes
Sighted at: 02/12/2025 @ 05:55:31
Ignore Similarity: no
Tags: persistence, startup-folder, metasploit, backdoor
Description: Executable located in the Administrator’s Startup folder, configured to execute automatically at logon. Matches YARA rules associated with Metasploit payloads, suggesting persistence behavior.
4. Listening Process – winfix.exe

Type: other
Value: winfix.exe listening on 0.0.0.0:4444
TLP: TLP:Amber
PAP: PAP:Amber
Is IOC: yes (backdoor-like behavior)
Has been sighted: yes
Sighted at: 02/12/2025 @ 05:55:31
Ignore Similarity: no
Tags: backdoor, network-listener, post-exploitation
Description: Process identified by LOKI as actively listening on port 4444. This behavior is consistent with backdoor or bind shell payloads commonly used in post-compromise scenarios.
5. Suspicious Registry Hive Copy

Type: filename
Value: C:\Users\Public\89852140106261f4bda5e815876583e8
TLP: TLP:Amber
PAP: PAP:Amber
Is IOC: yes (sensitive credential data exposure)
Has been sighted: yes
Sighted at: 02/12/2025 @ 05:57:47
Ignore Similarity: no
Tags: credential-access, sam-hive, registry
Description: Registry hive file detected in a public directory. Matches YARA rules for a SAM database copy, which contains sensitive local account credential data.
6. Malicious PowerShell Script in System Directory

Type: filename
Value: C:\Windows\Disable.ps1
TLP: TLP:Amber
PAP: PAP:Amber
Is IOC: yes (defense evasion behavior)
Has been sighted: yes
Sighted at: 02/12/2025 @ 06:00:33
Ignore Similarity: no
Tags: powershell, defense-evasion, script
Description: PowerShell script found in a system directory with a high risk score. The script is associated with disabling security features and performing self-modifying actions, indicating malicious intent.
7. File Hash – Disable.ps1 (MD5)

Type: hash
Value: 7d77408e1c6d11bf5623cd777444e8b8
TLP: TLP:Amber
PAP: PAP:Amber
Is IOC: yes (confirmed malicious via threat intelligence)
Has been sighted: yes
Sighted at: 02/12/2025 @ 06:00:33
Ignore Similarity: no
Tags: hash, powershell, malware
Description: MD5 hash associated with Disable.ps1. Cross-referenced with threat intelligence sources and confirmed to be linked to disabling security features activity.
After all observables are added, click "Confirm".

Content Image

Step 6: Next, go to TTPs. Click the "+" button to add TTPs.

Content Image

Set the "Occur date" to: 02/12/2025 @ 05:55:31
Select the following Techniques:

Execution:

T1059.001 – Command and Scripting Interpreter: PowerShell
Reason: PowerShell scripts were identified on the system, including a script placed in a system directory (Disable.ps1), indicating script-based execution activity.
Persistence:

T1547.001 – Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder
Reason: An executable (winfix.exe) was located in the Administrator’s Startup folder, ensuring automatic execution upon user logon and persistence across reboots.
Defense Evasion:

T1562.001 – Impair Defenses: Disable or Modify Tools
Reason: The PowerShell script Disable.ps1 is associated with disabling security features, consistent with attempts to weaken host-based protections and evade detection.
Credential Access:

T1003.002 – OS Credential Dumping: Security Account Manager (SAM)
Reason: A copy of the SAM registry hive was identified in a public directory, indicating access to stored credential material.
Content Image

After adding the TTPs, click "Confirm"

Content Image

Step 7: Next, go to Tasks. Click the "+" button to add a task.

Content Image

Fill in the task details, and assign it to an SOC 2 analyst (soc2@syntrix.com).

Task 1 — Initial Foothold Context

Title: Context on Potential Initial Foothold and Entry Point

Description: Multiple post-compromise artifacts were identified on the system, including credential access tooling, persistence mechanisms, and defense-evasion scripts. Reviewing available telemetry may help determine how initial access to the system was obtained, including whether the activity originated from user execution, external exposure, or another entry vector. Clarifying the initial foothold could assist in understanding the broader attack timeline.

Content Image

Next, click "Save and add another".

Task 2 — Malicious File and Script Analysis

Title: Context on Identified Executables and Scripts

Description: Several suspicious files were identified during host-based scanning, including winfix.exe, Disable.ps1, and haha.exe. Further analysis may help determine the true nature and purpose of these artifacts. Reviewing their functionality and execution context could provide insight into the actions performed on the system.

After adding all the tasks, click "Confirm".

Content Image

Finally, escalate the case to SOC level 2 by changing the case owner to an SOC 2 analyst (soc2@syntrix.com), as shown below:

Content Image

Content Image

Conclusion
The host-based scan conducted using the LOKI IOC scanner identified multiple high-risk artifacts on the system, indicating post-compromise activity. Findings included executables associated with credential access, files configured to persist across user logons, a process listening for incoming connections, and scripts placed in system directories that may impact security controls. The presence of a copied SAM registry hive further suggests access to sensitive credential-related data. All identified artifacts and related observables have been documented and escalated to SOC Level 2 for deeper analysis to determine the initial foothold, assess the impact of the malicious files, and evaluate the overall extent of the compromise.