# Configuring Antivirus

## Lab Overview

Apply FortiGate antivirus inspection to outgoing HTTP and email traffic. Block detected threats and treat Windows executables in email attachments as malware for policy enforcement.

![INE overview](images/lab-overview.png)

## 1. Prepare the lab appliance

Wait for the initial reset and boot to finish. Open the FortiGate GUI using the lab-provided access details and set the hostname to **FG1**. Confirm which interfaces carry client and internet traffic.

Use the interface inventory to identify the client-facing and upstream sides before attaching the antivirus profile. The interface page provides setup evidence. The profile settings and test cases below are based on the task materials.

![FortiGate interface inventory at 05:15](images/fortigate-interfaces.png)

## 2. Configure the antivirus profile

1. Open **Security Profiles > AntiVirus** and create a lab profile.
2. Enable scanning and select **Block**. Include HTTP and the email protocols carried by the lab policy. Check SMTP for outgoing mail and include IMAP or POP3 if those protocols traverse the same policy.
3. Enable **Treat Windows executables in email attachments as viruses** and save the profile. If the option is missing, check which features your FortiOS version supports in the selected inspection mode.

[Fortinet antivirus profile configuration](https://docs.fortinet.com/document/fortigate/7.4.1/administration-guide/922423/configuring-an-antivirus-profile)

## 3. Apply the profile to outgoing traffic

Open **Policy & Objects > Firewall Policy**. Edit the rule that matches traffic from the lab client network to the internet, enable **AntiVirus** under its security profiles, and select the profile you saved. Confirm the policy's interfaces, inspection mode, and service match. Enable traffic logging for validation.

[Fortinet LAN-to-WAN configuration](https://docs.fortinet.com/document/fortigate/7.4.4/ngfw-atp-deployment-guide/997305/lan-to-wan)

## 4. Verify the policy

| Test | Expected result |
| --- | --- |
| Normal HTTP request and ordinary test email | Traffic passes under the outgoing rule |
| EICAR test file over HTTP | On successful inspection, the transfer is blocked and an antivirus event is recorded |
| Known-benign Windows executable attached to a test email | The enabled attachment rule blocks it and records the antivirus event |

Check the antivirus logs for the policy ID, protocol, and action. If the traffic is encrypted, confirm that the lab's SSL inspection configuration allows content inspection for the tested protocol.

## Read the test evidence

1. Check which outbound policy handled the connection before diagnosing the antivirus profile. A working internet connection can be using a different rule.
2. Record the protocol, antivirus action, and matching policy ID for each test. A clean HTTP request establishes connectivity, while an EICAR event establishes enforcement.
3. Test the executable attachment using a harmless fixture over the mail protocol configured for the profile. If it passes, verify protocol selection and whether encryption prevented content inspection.

## Source Notes

The two supplied MP4s have identical SHA-256 hashes. The sampled recording covers evaluation-license setup and ends in the FortiGate interface inventory. The included frame is from approximately 05:15. The antivirus configuration steps come from the task screenshot and Fortinet documentation. The full recording and the task screenshot containing lab credentials are omitted. The verification table describes expected results.
