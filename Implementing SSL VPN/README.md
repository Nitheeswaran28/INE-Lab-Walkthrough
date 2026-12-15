# Implementing SSL VPN

## Lab Overview

Configure a Windows FortiClient to connect to FG1 using SSL VPN tunnel mode. Authenticate the gateway with a self-signed certificate and grant the local account `ssluser` access through the tunnel to `10.1.12.0/24`.

![INE lab overview](images/lab-overview.png)

## 1. Prepare FG1

Wait for the lab appliance to finish its initial reset and boot. Sign in with the lab-provided setup details and set the hostname to **FG1**. Identify the outside interface facing the Windows client and the inside interface that routes to `10.1.12.0/24`. The shared setup recording shows the interface inventory around 05:15.

Identify the interface facing the Windows client separately from the interface that routes to the protected network. The SSL VPN portal and FortiClient steps come from the task materials.

![FortiGate interface inventory at 05:15](../Configuring%20Antivirus/images/fortigate-interfaces.png)

Use the lab firmware that supports SSL VPN tunnel mode. FortiOS 7.6.3 and later removed this mode. [FortiClient SSL VPN configuration](https://docs.fortinet.com/document/forticlient/7.4.5/administration-guide/205286/configuring-ssl-vpn-connections)

## 2. Configure client and gateway authentication

1. In **User & Authentication**, create the local user `ssluser` and add it to a dedicated firewall group such as `SSL-VPN-USERS`.
2. Select or import a self-signed server certificate on FG1 whose subject alternative name matches the gateway name or IP used by FortiClient.
3. In **VPN > SSL-VPN Settings**, select the outside interface and an available listening port. Set the server certificate and choose a tunnel address pool that does not overlap the inside or client networks.
4. On Windows, verify the certificate fingerprint using the FortiGate console or another trusted lab channel, then trust the verified certificate for the lab connection. Verify that the FortiClient gateway matches the certificate identity.

## 3. Configure the tunnel and restrict access

1. Create an address object for `10.1.12.0/24`.
2. In **VPN > SSL-VPN Portals**, create a tunnel-mode portal with web mode disabled. Enable split tunneling based on policy destination and leave the routing override empty to derive routes from the applicable policy.
3. In **SSL-VPN Settings**, map `SSL-VPN-USERS` to this portal. Check that the fallback mapping grants no access.
4. Create a firewall policy from **ssl.root** to the inside interface with the tunnel pool and `SSL-VPN-USERS` as the source, `10.1.12.0/24` as the sole destination, and services that match the lab tests. Check for broader VPN policies. If the tunnel pool is routed without source NAT, ensure the inside network can route replies back through FG1.

The split tunnel controls which traffic FortiClient sends through the VPN. The firewall policy enforces which destinations that traffic can reach. [Fortinet split tunneling settings](https://docs.fortinet.com/document/fortigate/7.4.4/administration-guide/629245/split-tunneling-settings)

## 4. Configure FortiClient and verify

In FortiClient on Windows, open **Remote Access**, add an **SSL VPN** connection, and enter the FG1 outside address or hostname and the configured listening port. Connect as `ssluser`.

| Check | Expected result |
| --- | --- |
| Gateway certificate | Windows trusts the verified certificate and its identity matches the configured gateway |
| Authentication | Valid `ssluser` credentials connect. Invalid credentials are rejected |
| Routing | `route print -4` shows `10.1.12.0/24` through the VPN interface |
| Authorized access | A known service in `10.1.12.0/24` responds and matches the VPN policy |
| Other networks | No broader routes are installed by the VPN and no VPN policy permits another destination |

[FortiClient connection setup](https://docs.fortinet.com/document/forticlient/7.4.5/administration-guide/205286/configuring-ssl-vpn-connections)

## Diagnose each stage of the tunnel

1. If the client cannot reach the gateway, verify the configured external interface, listening port, and route to the server before investigating the account.
2. For a certificate error, compare the endpoint to the certificate identity and confirm Windows trusts the verified lab certificate. A password change will not correct a certificate mismatch.
3. After sign-in, compare the client route, firewall policy hit, and return path. A route to 10.1.12.0/24 proves the client knows where to send traffic, while a successful service response confirms forwarding in both directions.

## Source Notes

Both supplied MP4s match the previously reviewed FortiGate setup recording by SHA-256. This entry reuses its interface frame and derives the VPN steps from the lab task screenshot and Fortinet documentation. The full recordings and the screenshot containing lab credentials are omitted. The verification steps describe expected outcomes and were not run on the appliance.
