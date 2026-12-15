# Integrating FortiAnalyzer

## Lab Overview

Configure FG1 directly to forward logs to the lab FortiAnalyzer in real time while disabling FortiAnalyzer access to FortiGate configuration and data through the integration.

![INE lab overview](images/lab-overview.png)

## 1. Prepare FG1

Wait for the initial reset and boot to finish, sign in with the lab access details, and set the hostname to **FG1**. Identify the FortiAnalyzer management address from the lab topology. Use the Analyzer address rather than the FortiManager address.

Identify FG1's management path before entering the collector address. The setup frame does not show an Analyzer registration or received log event.

![FortiGate interface inventory at 05:15](../Configuring%20Antivirus/images/fortigate-interfaces.png)

## 2. Configure log forwarding on FG1

In the FortiGate CLI, replace `<FORTIANALYZER_IP>` with the lab FortiAnalyzer address.

```text
config log fortianalyzer setting
    set status enable
    set server <FORTIANALYZER_IP>
    set upload-option realtime
    set access-config disable
end
```

Real-time delivery forwards logs as they are generated instead of using a scheduled upload. The lab's REST API requirement corresponds to disabling FortiAnalyzer access to FortiGate configuration and data through this integration. The command applies to the FortiAnalyzer connection.

[FortiGate logging configuration](https://docs.fortinet.com/document/fortigate/7.2.2/administration-guide/250999/log-settings-and-targets) · [FortiAnalyzer CLI settings](https://docs.fortinet.com/document/fortigate/7.2.5/cli-reference/438620/config-log-fortianalyzer-setting)

## 3. Verify registration and log delivery

1. On FG1, use **Test Connectivity** in the FortiAnalyzer logging settings. If the device is pending authorization, authorize FG1 in **Device Manager** on FortiAnalyzer and rerun the test.
2. On FG1, run `show full-configuration log fortianalyzer setting` and confirm that logging is enabled, the destination is the Analyzer, upload is real-time, and configuration access is disabled.
3. Generate a brief web session from KaliPC through a policy that logs allowed traffic. Close the session if the policy records traffic at session end.
4. In FortiAnalyzer **Log View**, select FG1 and a recent time window. Confirm that a new forward traffic event appears with the expected KaliPC source, destination, and policy ID. A successful connectivity check confirms the connection. The matching event confirms ingestion.

[Fortinet connectivity and device authorization](https://docs.fortinet.com/document/fortigate/6.4.0/cookbook/788897/configuring-the-root-fortigate-and-downstream-fortigates) · [Fortinet logging settings and connectivity test](https://docs.fortinet.com/document/fortigate/7.2.2/administration-guide/250999/log-settings-and-targets)

## Isolate forwarding failures

1. Treat device registration, transport, and event creation as separate checks. An authorized FG1 can still show no traffic if the test policy never generates a log.
2. Check the matched policy ID in FG1 and search the same time window in Analyzer. If a local record exists but the remote copy is missing, check the configured collector address, upload mode, and Analyzer device filter.
3. The configuration-access setting is scoped to the Analyzer integration. Verify its saved value separately from the receipt of traffic events.

## Record a delivery test

Record the policy ID and the time at which a test session closes on KaliPC. Search by source and time on FG1 first, then by device, source, and time on FortiAnalyzer. This separates a forwarding failure from a firewall policy that generated no log.

When comparing timestamps, account for display time zones and clock skew. Real-time upload describes how FG1 sends logs. Delay can still occur before the event is generated or becomes searchable.

## Source Notes

Both MP4s match the shared FortiGate setup recording by SHA-256. This walkthrough links to the existing interface frame and uses the task screenshot and Fortinet documentation for integration steps. The full recordings and the screenshot containing lab credentials are omitted. Verification was documented and was not performed on the lab appliances.
