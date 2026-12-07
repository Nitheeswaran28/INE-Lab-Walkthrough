Step 1: Open the lab link to access the following machines:

Ubuntu Machine

[Redacted]

Windows Machine

[Redacted]

Task 1: Deploy the Wazuh agent on the Windows machine.

Step 2: First, access the Wazuh Dashboard on the Ubuntu machine using the following:
- URL: https://localhost
Note: Accept the certificate warning
[Redacted]
[Redacted]

[Redacted]


[Redacted]

There is currently no active agent connected to the Wazuh server. So now, first let's check the IP address of the Wazuh server machine.

Command:
```
ip addr
```

[Redacted]

The IP address of the Ubuntu machine where Wazuh is running is: 10.0.31.23

Step 3: Next, switch to the Windows machine. The Wazuh agent installer is on the Administrator's Desktop. Run the following commands to deploy the Wazuh agent:

Commands:
```
cd Desktop
msiexec.exe /i wazuh-agent-4.3.10-1.msi /q WAZUH_MANAGER=10.0.31.23 WAZUH_REGISTRATION_SERVER=10.0.31.23 WAZUH_AGENT_GROUP=default
```

[Redacted]

Wait for a few minutes and then start the Wazuh Agent service using the following command:

Command:
```
Start-Service -Name WazuhSvc
```

[Redacted]

Step 4: Now, switch to the Ubuntu machine and refresh the Wazuh Dashboard page till you see an active agent:

[Redacted]

Task 2: Configure the Wazuh agent to forward Sysmon logs to the manager

Step 5: Next, open /var/ossec/etc/shared/default/agent.conf and add the following block to configure the Wazuh agent to forward Sysmon logs:
```
<agent_config os="windows">
  <localfile>
    <location>Microsoft-Windows-Sysmon/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>
</agent_config>
```

[Redacted]

Task 3: Create a rule to detect when a new task has been scheduled

Step 6: Next, add the following rules to /var/ossec/etc/rules/local_rules.xml.
```
<group name="windows,sysmon,">

  <rule id="115006" level="6">
    <if_group>windows</if_group>
    <field name="win.eventdata.ruleName" type="pcre2">^technique_id=T1053,technique_name=Scheduled Task$</field>
    <field name="win.eventdata.eventType" type="pcre2">^CreateKey$</field>
    <description>A Newly Scheduled Task has been Detected on $(win.system.computer)</description>
    <mitre>
        <id>T1053</id>
    </mitre>
  </rule>
  <rule id="115007" level="0">
    <if_sid>115006</if_sid>
    <field name="win.eventdata.targetObject" type="pcre2">^HKLM\\\\SOFTWARE\\\\Microsoft\\\\Windows NT\\\\CurrentVersion\\\\Schedule\\\\TaskCache\\\\Tree\\\\Microsoft\\\\Windows\\\\UpdateOrchestrator$</field>
    <description>Suppression rule for scheduled task created by update orchestrator</description>
  </rule>
</group>
```

[Redacted]

Task 4: Create an active response script to analyze the newly created task

Step 7: Next, switch to the Windows machine and create an active response script named analyze-scheduled-task.cmd with the following content in the C:\Program Files (x86)\ossec-agent\active-response\bin\ directory. This script will be used to analyze the newly created task.
```
[Original batch implementation omitted because it embeds raw alert input in a PowerShell command.]
```

[Redacted]

Task 5: Configure Wazuh server to trigger the active response script when a new scheduled task is created

Step 8: Next, configure Wazuh server to trigger the active response script when a new scheduled task is created. To do this, add the following in the /var/ossec/etc/ossec.conf file:
```
<command>
   <name>analyze-scheduled-task</name>
   <executable>analyze-scheduled-task.cmd</executable>
   <timeout_allowed>no</timeout_allowed>
</command>
<active-response>
   <disabled>no</disabled>
   <command>analyze-scheduled-task</command>
   <location>local</location>
   <rules_id>115006</rules_id>
</active-response>
```

[Redacted]

Now, restart the Wazuh manager.

Command:
```
systemctl restart wazuh-manager
```
Task 6: Configure the Wazuh agent to monitor the active response log

Step 9: Add the following lines in the agent_config block in /var/ossec/etc/shared/default/agent.conf to configure the Wazuh agent to monitor the active response log:
```
<localfile>
   <location>logs\scheduled-tasks.log</location>
   <log_format>syslog</log_format>
</localfile>
```

[Redacted]

Task 7: Create a rule to present the content of the scheduled task on the Wazuh dashboard

Step 10: Next, add the following rules in /var/ossec/etc/rules/local_rules.xml to trigger an alert with the decoded content from the logs on the Wazuh dashboard:
```
<rule id="115008" level="10">
    <decoded_as>json</decoded_as>
    <field name="ScheduledTaskAR.Arguments" type="pcre2" negate="yes">^null$</field>
    <field name="TaskName" type="pcre2">(.|\s)*\S(.|\s)*</field>
    <description>A new scheduled task "$(TaskName)" has been created on "$(ScheduledTaskAR.CimSystemProperties.ServerName)". The task will execute the command - "$(ScheduledTaskAR.Execute) $(ScheduledTaskAR.Arguments)".</description>
    <mitre>
        <id>T1053</id>
    </mitre>
  </rule>

  <rule id="115009" level="10">
    <decoded_as>json</decoded_as>
    <field name="ScheduledTaskAR.Arguments" type="pcre2">^null$</field>
    <field name="TaskName" type="pcre2">(.|\s)*\S(.|\s)*</field>
    <description>A new scheduled task "$(TaskName)" has been created on "$(ScheduledTaskAR.CimSystemProperties.ServerName)". The task will execute the command - "$(ScheduledTaskAR.Execute)".</description>
    <mitre>
        <id>T1053</id>
    </mitre>
  </rule>
```

[Redacted]

Restart the Wazuh manager.

Command:
```
systemctl restart wazuh-manager
```
Task 8: Run T1053.005-1 (Scheduled Task) atomic test and detect its activity.

[Redacted]

Command:
```
Import-Module "C:\AtomicRedTeam\invoke-atomicredteam\Invoke-AtomicRedTeam.psd1" -Force
```

[Redacted]

Step 12: Run the following command to see the details of the technique that we will be using:

Command:
```
[Redacted]
```

[Redacted]

This test will create two scheduled tasks that will run calc.exe on user logon or system startup. The exact commands can be seen here.

Step 13: Now, run this test using the following command:

Command:
```
[Redacted]
```

[Redacted]

Step 14: Now, check if the alerts were generated on Wazuh Dashboard by navigating to Security Events.

[Redacted]

The active response script was triggered and the content of the scheduled task can be seen on the Wazuh dashboard.
In this lab, we learned how to integrate Wazuh with Sysmon to monitor the Windows task scheduler for detecting attack persistence. We also created an active response script to extract the content of the scheduled task from the endpoint and present it on the Wazuh Dashboard.