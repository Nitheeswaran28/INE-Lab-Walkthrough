# Enabling User Authentication

## Lab Overview

Require members of the FortiGate `USERS` group to authenticate through a captive portal before browsing the web. Allow outbound DNS to the lab resolver before sign-in.

![INE lab overview](images/lab-overview.png)

## 1. Prepare the FortiGate

Wait for the initial lab reset and boot to finish. Sign in with the lab-provided setup details, set the hostname to **FG1**, and identify the inside and outside interfaces. The shared setup recording shows the interface inventory around 05:15.

Identify the client-facing and upstream interfaces in the setup view before creating the DNS and web rules. The captive portal and group membership settings come from the lab task.

![FortiGate interface inventory at 05:15](../Configuring%20Antivirus/images/fortigate-interfaces.png)

## 2. Create the local account and group

1. Under **User & Authentication > User Definition**, create the local user `user1` with a password chosen for the lab.
2. Under **User & Authentication > User Groups**, create a **Firewall** group named `USERS`.
3. Add `user1` and any other authorized internal lab accounts to `USERS`.

[Fortinet firewall user groups](https://docs.fortinet.com/document/fortigate/7.6.0/administration-guide/029900/user-groups)

## 3. Configure inside-to-outside policies

Use policy-based authentication with a local FortiGate sign-in prompt. Keep the DNS exemption narrow and check rule order.

| Order | Source | Destination and service | Action |
| --- | --- | --- | --- |
| 1 | Inside client subnet | Lab resolver, DNS on TCP and UDP 53 | Accept without user authentication |
| 2 | Inside client subnet and `USERS` group | Outside, HTTP and HTTPS | Accept after authentication |
| Fallback | Unmatched traffic | Outside, any service | Deny |

In **Policy & Objects > Firewall Policy**, select the inside and outside interfaces for both rules. In the web rule, add `USERS` to the source users or groups. Enable source NAT where the lab's upstream routing requires it. Check for broader outbound allow rules that would let unauthenticated clients browse. Begin the portal test with an HTTP URL so the browser can follow the redirect.

[Fortinet firewall user groups](https://docs.fortinet.com/document/fortigate/7.6.0/administration-guide/029900/user-groups) · [Fortinet captive portal behavior](https://docs.fortinet.com/document/fortigate/7.2.7/administration-guide/934626/captive-portals)

## 4. Verify from an inside client

| Test | Expected result |
| --- | --- |
| Query the lab DNS resolver before signing in | Name resolution succeeds without a prompt |
| Open an HTTP site from a fresh unauthenticated session | The FortiGate sign-in page appears |
| Submit an incorrect password or use an account outside `USERS` | Web access remains blocked |
| Sign in as `user1` and retry HTTP and HTTPS | Both match the authenticated web rule |

Review firewall and authentication logs for the matching policy and user identity. Clear the existing FortiGate authentication session or use a different test client before repeating the unauthenticated tests.

## Verify identity and policy matching

1. Before signing in, test DNS against the configured resolver and record the DNS rule hit. Then request a plain HTTP URL and confirm the response leads to the expected FG1 portal.
2. After signing in, check that the permitted web log includes the expected user and policy. Repeat with an account outside USERS from a fresh client to confirm the group restriction.
3. If a private browser window still gets access, check FG1 for a cached authentication session tied to the client. Browser cookies alone may not determine the firewall's session state.

## Source Notes

Both supplied videos have identical SHA-256 hashes and match the setup recording used for Configuring Antivirus. The sampled video shows appliance setup, so the walkthrough references the existing interface frame and uses the task screenshot and Fortinet documentation for the authentication steps. The full recordings and the task screenshot containing lab credentials are omitted. Verification results are expected outcomes.
