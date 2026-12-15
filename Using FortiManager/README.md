# Using FortiManager

## Lab Overview

Prepare FG1 for centralized policy management, map its local zones to FortiManager interfaces, and install an outbound policy package that logs web traffic and denied sessions.

![INE lab overview](images/lab-overview.png)

## 1. Initialize FG1

Wait for the lab's initial reset and boot to finish. Sign in with the lab-provided setup details and set the hostname to **FG1**. Use the supplied topology to configure the interface addresses. Add `port2` to **INSIDE**, add `port3` to **OUTSIDE**, and configure a default route via R1's address on the outside subnet. Verify that FG1 can reach R1 and FortiManager before installing policy.

Use the physical interface names as the starting point for the zone mapping. Apply the port assignments from the lab topology and confirm both mappings in FortiManager.

![FortiGate interface inventory at 05:15](../Configuring%20Antivirus/images/fortigate-interfaces.png)

## 2. Map the zones

In FortiManager, select FG1's ADOM and confirm that FG1 and its current configuration are present in **Device Manager**. Under **Policy & Objects > Normalized Interface**, create or review the following per-device mappings.

| FortiManager interface | FG1 zone | Member |
| --- | --- | --- |
| `FM_INSIDE` | `INSIDE` | `port2` |
| `FM_OUTSIDE` | `OUTSIDE` | `port3` |

Open **Normalized Interface Preview** for FG1 to verify both mappings. [Fortinet interface normalization](https://docs.fortinet.com/document/fortimanager/6.4.0/new-features/837461)

## 3. Build the outbound policy package

For traffic from `FM_INSIDE` to `FM_OUTSIDE`, install the following rules in order. Apply source NAT on the allow rule if required by the lab's return routing.

| Order | Services | Action | Logging |
| --- | --- | --- | --- |
| 1 | DNS, HTTP, HTTPS | Accept | Log all allowed sessions |
| 2 | All remaining services | Deny | Log denied traffic |

Check for an earlier broad allow that would bypass the intended service restrictions. FortiGate traffic logs provide session records for policy validation.

## 4. Preview, install, and verify

1. Open **Install Wizard**, choose **Install Policy Package & Device Settings**, and select the package and FG1.
2. Review the preview for interface, route, policy order, and logging changes. Install and confirm the result.
3. If validation identifies the lab's `vpn certificate ca` object as the blocker, check its references and remove the unused object from the lab package, then preview again.
4. From KaliPC, test DNS and HTTP/HTTPS access and generate outbound traffic using a service outside the allow list. In FG1 traffic logs, verify that allowed web sessions hit the accept rule and the other test traffic hits the logged deny rule.

[Fortinet policy package and device settings installation](https://docs.fortinet.com/document/fortimanager/7.6.3/administration-guide/153046/installing-policy-packages-and-device-settings)

## Validate the route, policy, and logs together

1. On FG1, inspect the active default route and confirm that the R1 next hop resolves through port3. A configured route can be inactive if its interface or next hop is unavailable.
2. From KaliPC, record one DNS lookup, one HTTP request, and one HTTPS request. A working DNS lookup with failing web traffic points to a different policy or routing issue than a failed lookup.
3. Confirm the web log records the accept policy and the blocked test records the deny policy. If logs are written at session end, close the test connection before searching.

## Inspect the running FortiGate configuration

On FG1, use `show system zone` to confirm physical membership and `get router info routing-table all` to confirm the active default route. Compare both with the installation preview. The zone names in the running policies should resolve to the local zones, while the package uses the normalized names.

Check the policy ID and action on one allowed HTTPS session and one denied session. If the wrong policy ID appears, inspect sequence and direction before changing service objects.

## Source Notes

Both supplied MP4s match the previously reviewed FortiGate setup recording by SHA-256. This entry reuses its interface frame. The configuration steps come from the lab screenshots and Fortinet documentation. The full recordings and screenshots containing lab credentials were omitted. The installation and traffic tests were documented but not run on the appliances.
