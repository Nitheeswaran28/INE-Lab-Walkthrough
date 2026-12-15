# Integrating FortiGate

## Lab Overview

Discover and authorize FG1 in FortiManager, then import its existing policies and objects. Where an object conflicts, retain the value from FG1.

![INE lab overview](images/lab-overview.png)

## 1. Prepare FG1

Wait for the lab's initial reset and boot to finish. Sign in with the lab-provided setup details and set the hostname to **FG1**. Record the management IP, serial number, and FortiOS version so you can confirm the wizard discovers the correct device.

Use the interface view to confirm the management interface and its address, then verify FG1's identity in Discover Device. The shared recording ends during setup. The wizard and import steps come from the lab task.

![FortiGate interface inventory at 05:15](../Configuring%20Antivirus/images/fortigate-interfaces.png)

## 2. Discover and authorize the firewall

1. On FortiManager, select the lab ADOM if ADOMs are enabled. Open **Device Manager > Device & Groups > Add Device**.
2. Choose **Discover Device** and enter FG1's management address from the topology. Authenticate with the lab-provided FortiGate credentials when prompted. Depending on the firmware, authentication may appear inside the wizard or in a FortiGate login window.
3. Confirm the discovered device and approve the management connection. Complete the wizard, then verify that FG1 appears in the selected ADOM and that FortiManager has retrieved its device configuration.

[Fortinet online device discovery](https://docs.fortinet.com/document/fortimanager/latest/administration-guide/398671/adding-online-devices-using-discover-mode)

## 3. Import the policy and objects

1. Open the **Import Policy** wizard for FG1, either from the discovery workflow if offered or from **Device Manager** after discovery. Select the appropriate VDOM if prompted and name the imported policy package.
2. Review interface mappings and select the existing policies and referenced objects. On the conflict page, choose **FortiGate** for each conflicting value. This imports FG1's definition into the ADOM and can affect other packages that reference the shared object. Review the affected objects before confirming the override.
3. Complete the import and review its report. In **Policy & Objects**, open the imported package and confirm that rule order, interface mappings, and representative conflicting object values match FG1.

[Fortinet policy and object import](https://docs.fortinet.com/document/fortimanager/7.4.9/administration-guide/337348/importing-policies-and-objects)

## 4. Verify the integration

Confirm that FG1 is authorized and connected, its device settings were retrieved, and the policy package appears in FortiManager. Compare the imported values with the live FortiGate where a conflict was resolved. The requested workflow ends with the import into FortiManager.

## Compare the imported configuration

1. Record the FG1 serial, ADOM, and VDOM before discovery. Verify the same identifiers in the imported package so an apparently successful import cannot be mistaken for the correct device.
2. For a conflicting address object, compare its subnet or range and where it is used before choosing the FG1 value. Then check the object once in the ADOM and again in a rule that references it.
3. If device settings appear but the policies are missing, verify the import report and selected VDOM. Device discovery and policy import have separate completion states.

## What to compare after import

For a representative address object, compare the name, type, subnet or range, and the rules referencing it. For a representative policy, compare sequence, source and destination interfaces, address objects, service, action, and logging. A policy package can import successfully while an incorrect zone mapping would still cause problems on a later installation.

If the device is discoverable but its configuration is unavailable, check the authorization result, ADOM compatibility, and connectivity from FortiManager to FG1. Clear those issues before rerunning the import.

## Source Notes

Both supplied MP4s match the shared FortiGate setup recording by SHA-256. This entry links to its existing interface frame and uses the lab screenshots and Fortinet documentation for discovery and import. The full recordings and the task screenshot containing credentials are omitted. Discovery and import were documented without running them on the lab appliances.
