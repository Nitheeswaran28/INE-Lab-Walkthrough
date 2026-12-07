This task involves exporting critical Windows Event Logs from the target system using the built-in wevtutil command-line utility. These logs will be used for later parsing and analysis tasks.
1. Click on the Start menu and search for "cmd".
2. Right-click on "Command Prompt" and select "Run as administrator".

[Content Image](https://assets.ine.com/lab/learningpath/d0d1d47e62121c80a2bda929ab9121d1299604ada7ade88307bed21e81c3a1cd.png)

Before exporting, you will need to create/specify a destination. In this lab, an output/destination folder for exports has already been created for you: C:\Users\Administrator\Desktop\Exports\
1. Use the following commands to export each log into .evtx format:
```
wevtutil epl Security C:\Users\Administrator\Desktop\Exports\Security.evtx
wevtutil epl System C:\Users\Administrator\Desktop\Exports\System.evtx
wevtutil epl Application C:\Users\Administrator\Desktop\Exports\Application.evtx
wevtutil epl Microsoft-Windows-Sysmon/Operational C:\Users\Administrator\Desktop\Exports\Sysmon.evtx
```

[Content Image](https://assets.ine.com/lab/learningpath/3036a3059a7fa6a496cc161f296da0599d651f45bf5120443127bffccdb03432.png)

1. Navigate to the output folder C:\Users\Administrator\Desktop\Exports\ and confirm the .evtx files are present and correctly named.

[Content Image](https://assets.ine.com/lab/learningpath/d0e89ccd987b62ca1298ee60917a8498e34a3e85c6e1f20aa9c41339a14b712f.png)

You have successfully exported key Windows Event Logs using wevtutil. These .evtx files will be used in the next tasks for parsing and analysis.
- In this task, you will use EvtxECmd to parse the .evtx files exported in Task 1.
- This tool converts event logs into structured .csv files that are easier to filter, analyze, and correlate in later tasks.
- EvtxECmd has already been downloaded for you and is accessible in the Tools directory: C:\Users\Administrator\Desktop\Tools\EvtxECmd

[Content Image](https://assets.ine.com/lab/learningpath/2ba8cd7b45a11593d572cc7db948864b0c63983ec46290c16eb0e0de1651f615.png)

1. Open Command Prompt as Administrator.
2. Navigate to the folder where EvtxECmd is located.
```
cd C:\Users\Administrator\Desktop\Tools\EvtxECmd
```

[Content Image](https://assets.ine.com/lab/learningpath/5f1e64745cac019199a1f23461897634deee5a2041f2e219543135d1d66f6fca.png)

In this lab, we will be limiting our focus to the Security channel and the Sysmon event logs.
1. Use the -f flag to specify the input .evtx file and the --csv flag to specify the output directory:
```
EvtxECmd.exe -f C:\Users\Administrator\Desktop\Exports\Security.evtx --csv C:\Users\Administrator\Desktop\Exports\Security
EvtxECmd.exe -f C:\Users\Administrator\Desktop\Exports\Sysmon.evtx --csv C:\Users\Administrator\Desktop\Exports\Sysmon
```

[Content Image](https://assets.ine.com/lab/learningpath/cc7c90ea6757eac3e2db587352f449a6fef02aa8268f0b506e488e3e5f981d49.png)


[Content Image](https://assets.ine.com/lab/learningpath/41cb89c884f7db87d9a4e62b7e38e6bc1ce8adf30dc4bb30e0bba3c119805102.png)

Navigate to the directory/folder where you saved the parsed logs and confirm that .csv files have been created for each .evtx input.

[Content Image](https://assets.ine.com/lab/learningpath/a107d2d7990b899a6e8d196b54d13c072a020f53142044e2b83a42d7c6a9df67.png)

You have now successfully parsed the Windows Event Logs into structured CSV format using EvtxECmd. These files will be used in the following tasks for log analysis and timeline construction.
- In this task, you will use Timeline Explorer to review and analyze the parsed event logs from Task 2.
- Timeline Explorer provides a visual interface to sort, filter, and correlate events by timestamp to help reconstruct a timeline of attacker activity.
1. Navigate to the folder where Timeline Explorer is located: C:\Users\Administrator\Desktop\Tools\TimelineExplorer\TimelineExplorer\
2. Double-click on TimelineExplorer.exe to launch the tool.

[Content Image](https://assets.ine.com/lab/learningpath/f51d76c4dae4f9d79060a5ced70b9f8814d11f6e06840595e3a26d60b5dd6ecc.png)

1. Drag and drop one of the parsed .csv files (e.g., Sysmon.csv) from the C:\Users\Administrator\Desktop\Exports\Sysmon\ directory into the Timeline Explorer window.

[Content Image](https://assets.ine.com/lab/learningpath/c803cb1df6c74479c2814a1c55e52625569998103973d6b06ef7bb4723aa7714.png)

1. The data will load into a table format sorted by the TimeCreated column.

[Content Image](https://assets.ine.com/lab/learningpath/a9ea43e3f9464db3fdf0504b88128541047f7571596dc25c8fb93ef5f3445b62.png)

1. Scroll through the events and examine columns like:
2. TimeCreated
3. EventID
4. Image or CommandLine (if present)
5. Sort the data by TimeCreated to view the chronological sequence of events.

[Content Image](https://assets.ine.com/lab/learningpath/9de23da1a96b2222ac401a3917a16a7156e8b08796f9684e0d86acb075847b0e.png)

Use the filter bar to narrow down events: - Example: Filter EventID == 1 to show process creation events.

[Content Image](https://assets.ine.com/lab/learningpath/a24d1efce31b02fce75f883520ec47ae3a09853305a0841a15f90c613af46792.png)

- Example: Filter Executable Info contains powershell to identify suspicious script execution.

[Content Image](https://assets.ine.com/lab/learningpath/8ac11cfc2aff462d930976f9676aeaa97a7804c5dd3c33ee4a966d30842bfc2e.png)

- Applying both of the filters will allow you to identify malicious execution of PowerShell. As shown in the following screenshot, it appears that PowerShell was used to download and execute a PowerShell implementation of Mimikatz for the purpose of dumping credentials.

[Content Image](https://assets.ine.com/lab/learningpath/2bbb5da255d5f5d99d8992e7b727afb3f928e9da0fa7fee549533e9fb0c8aba4.png)

Review the filtered and sorted data to: - Identify logon events and follow-up processes - Detect signs of persistence like scheduled tasks or new services - Correlate activity across multiple logs if merged into one CSV

[Content Image](https://assets.ine.com/lab/learningpath/e42456e1b7cc1d72d790908a3cf225e2ca1d41efa8fd61a71ae6e83c3e676374.png)

You have successfully used Timeline Explorer to analyze parsed Windows event logs. This step enables you to visualize attacker behavior and build a coherent timeline of events, which is crucial in incident response investigations.
- In this task, you will use Chainsaw*, a fast forensic triage tool, to *scan parsed Windows Event Logs using Sigma detection rules.
- This process helps identify suspicious activity, such as unauthorized logons, PowerShell abuse, or persistence mechanisms.
- Open Command Prompt or PowerShell as Administrator and navigate to the Chainsaw directory: C:\Users\Administrator\Desktop\Tools\chainsaw_all_platforms+rules\chainsaw

[Content Image](https://assets.ine.com/lab/learningpath/e8264a5ab31f71f2db5b0f6e01ef40c99bc095eb70fc45456f52db8e45aca207.png)

- Parsed .evtx logs (from Task 1) should be located in C:\Users\Administrator\Desktop\Exports\
- Sigma rules are in the rules subfolder of the current directory: C:\Users\Administrator\Desktop\Tools\chainsaw_all_platforms+rules\chainsaw\sigma
- The mapping file is located in: C:\Users\Administrator\Desktop\Tools\chainsaw_all_platforms+rules\chainsaw\mappings

[Content Image](https://assets.ine.com/lab/learningpath/91a6784b5fb987c213f4eabf15c855bed0ca744e4e4e86045fcf91b05eae652b.png)

- Use the following command to run Chainsaw against the Sysmon.evtx file using Sigma rules:

```
.\chainsaw_x86_64-pc-windows-msvc.exe hunt C:\Users\Administrator\Desktop\Exports\Sysmon.evtx -s C:\Users\Administrator\Desktop\Tools\chainsaw_all_platforms+rules\chainsaw\sigma\ --mapping C:\Users\Administrator\Desktop\Tools\chainsaw_all_platforms+rules\chainsaw\mappings\sigma-event-logs-all.yml --csv --output Output\sysmon
```
[Content Image](https://assets.ine.com/lab/learningpath/7b4930a12a529562158f424867c43447d1ca124f0e7e4d8f99c8c9f7e637c202.png)

This command will scan the Security.evtx log and output any rule matches to a specified folder.
- The -s flag specifies the path of the directory containing the Sigma rules.
- The --mapping flag specifies the Sigmap mapping file.
- The --csv and --output flags specify the format of the output and the output destination.

[Content Image](https://assets.ine.com/lab/learningpath/7f9c308b1d1185e83e8b6f39c11cdfc07b4b346a3de15387855bcdfa331e11be.png)

- Navigate to the output directory and open the resulting .csv file. Review:
  - Timestamps of detected events
  - Matched Sigma rule names
  - Associated process names, event IDs, or user accounts
- As shown in the following screenshot, you can drag and drop the .csv file generated by Chainsaw into Timeline Explorer for analysis.

[Content Image](https://assets.ine.com/lab/learningpath/5f4217062805d48ab00a92ae5f611caf6b14dea17b244fea8b375597e58dd152.png)

You have successfully used Chainsaw and Sigma rules to identify suspicious events in Windows event logs. This automated detection step streamlines the triage process and enhances your ability to spot adversary tactics efficiently.