# Using FortiAnalyzer

## Lab Overview

Add FG1 to the `CENTRAL` device group, configure log retention and rollover, and verify that FortiAnalyzer receives HTTPS traffic logs from the group.

![INE lab overview](images/lab-overview.png)

## 1. Register FG1 and assign the device group

1. Wait for the initial FortiGate reset and boot to finish. Sign in using the lab access details and set the hostname to **FG1**.
2. In FortiGate **Log & Report > Log Settings**, enable forwarding to the lab FortiAnalyzer and enter its management address. Enable allowed-traffic logging on the outbound firewall policy used by KaliPC.
3. In FortiAnalyzer **Device Manager**, select the ADOM that contains FG1 and authorize the device if it is pending. Create or open the `CENTRAL` device group and add FG1. Confirm the group membership and that FG1 is sending logs.

The frame establishes where to inspect FG1's interfaces. Use the separate Analyzer topology for the collector address and verify incoming logs in Analyzer.

![FortiGate interface inventory at 05:15](../Configuring%20Antivirus/images/fortigate-interfaces.png)

## 2. Configure file retention and rollover

In FortiAnalyzer **System Settings > Advanced**, configure these settings. Menu names and placement can vary by release.

| Setting | Value |
| --- | --- |
| File Management, automatic deletion of device log files | Older than **90 days** |
| File Management, automatic deletion of quarantined files | Older than **30 days** |
| Device Log Setting, roll the active log file when its size exceeds | **400 MB** |

Apply the settings and reopen the pages to confirm the saved values. Rollover closes the active log file and starts a new one. Retention controls when older files are eligible for deletion.

[Fortinet file management](https://docs.fortinet.com/document/fortianalyzer/6.2.3/administration-guide/976656/file-management) · [Fortinet log rollover settings](https://docs.fortinet.com/document/fortianalyzer/8.0.0/administration-guide/816494/configuring-rolling-and-uploading-of-logs-using-the-gui)

## 3. Generate and verify HTTPS traffic

1. On KaliPC, browse to an approved HTTPS site whose destination IP FortiAnalyzer classifies as India. Note the time and close the browser tab so that session-end logging can occur.
2. In FortiAnalyzer **Log View**, open FortiGate forward traffic logs. Select `CENTRAL` as the device scope and use a time window covering the test.
3. Verify ingestion without the HTTPS and country filters first. Check the device name and timestamp for each expected member. If FG1 is the only member, look for FG1 records.
4. Add both conditions: **Service = HTTPS** and **Destination Country = India**. Confirm a matching record has the expected KaliPC source, FG1 device name, destination, and time.

If the filtered view is empty, check the generated session without the country filter. An Indian website can use a CDN address that FortiAnalyzer classifies elsewhere. The filter matches destination-IP geolocation.

## Distinguish retention, rollover, and filtering

1. Record whether you are changing appliance file deletion or an ADOM storage policy. The 90-day and 30-day settings are independent of the active file's 400 MB rollover threshold.
2. Before applying the country filter, open the KaliPC session and inspect the destination country FortiAnalyzer actually recorded. Use the destination field rather than the site's domain suffix.
3. For CENTRAL coverage, compare the group membership with device names seen in the unfiltered time range. An idle device may need a fresh logged test before it appears.

## Save the evidence for each objective

Capture the CENTRAL membership list, the pair of retention values, the rollover threshold, and one filtered traffic record. The 400 MB setting can be verified from configuration without filling the appliance disk.

For the traffic record, retain the device, action, service, destination IP and country, and event timestamp. These fields show whether the search demonstrated ingestion and both filter criteria.

## Source Notes

Both supplied MP4s match the shared FortiGate setup recording by SHA-256. The entry reuses its existing interface frame. The FortiAnalyzer tasks come from the supplied screenshots and Fortinet documentation. The full recordings and the task screenshot containing lab credentials are omitted. The validation steps were not run on the lab appliances.
