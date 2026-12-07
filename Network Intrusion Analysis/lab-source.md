Step 1: Open the lab link to access the ubuntu machine:


The pcapng file is availble on Desktop.


Step 2: Open Wireshark. Go to File > Open.


Load the intrusion-analysis.pcapng file present at /root/Desktop.


It may take a few seconds to load.

Step 3: Now, to find out the IP that conducted port scannning, you can go to Statistics > Conversations.


And then go to the TCP tab.


You will see a lot of requests from 10.0.0.101 utilizing the same port specified by Address A and Port A respectively, to different ports on the system specified by Port B. So, the attacker with IP 10.0.0.101 performed port scanning. Now, you can now close this window.

Another way to determine port scanning activity, specifically TCP SYN / stealth port scans is by using the following filter:

Filter:

tcp.flags.syn==1 and tcp.flags.ack==0 and tcp.window_size <= 1024
This filter looks for TCP packets with SYN flag set, ACK flag not set and the Window size <= 1024 bytes.



Task 1: Determine if the server experienced any brute force attacks.
Step 4: Apply the following filter to identify the port where most of the communication is occurring.

ip.src==10.0.0.222 and tcp.flags==0x12
- ip.src==10.0.0.222: The source IP address is 10.0.0.222. This condition filters packets that were sent from the IP address 10.0.0.222. - tcp.flags==0x12: The TCP flags in the TCP header match the hexadecimal value 0x12. In binary, 0x12 is 00010010. In TCP headers, this corresponds to the SYN (Synchronize) and ACK (Acknowledgment) flags being set. This condition filters packets where both the SYN and ACK flags are set.
This filter captures TCP packets sent from the IP address 10.0.0.222 where both the SYN and ACK flags are set. These packets typically indicate the acknowledgment of a SYN packet sent.


We can see most of communication is happend on port 21 of the ip address 10.0.0.222.


Apply the following filter to check for potential brute force attacks on the FTP server.

ftp

From the above image we can confirm that the attacker is bruteforcing the ftp server.

Task 2: Identify the compromised user account.
Step 5: We will verify whether the attacker has made successful login attempts or not. Let's use the filter to quickly check.

framecontains "Login successful"

Step 6: Identify the user whose account has been compromised by following the TCP Stream as depicted in the image.


In the image we can see that the "ftpuser" has been compromised and his password is [redacted].


Task 3: Investigate which files the attacker downloaded from the web application directory.
Step 7: Let's craft a filter which can capture packets related to file retrievals initiated by the IP address 10.0.0.101. Using this filter we can see what are the files that were downloaded by attacker.

ip.src==10.0.0.101 and frame contains "RETR"
In FTP, "RETR" is a command used to request the retrieval of a file from the FTP server.

We can observe that the attacker has downloaded multiple files, including sensitive data such as gitconfig and config.db, as indicated in the image.


Task 4: Find out if the attacker put a backdoor to gain access to the server.
Step 8: Let's craft a filter which can capture packets related to file uploads initiated by the IP address 10.0.0.101. Using this filter we can see what is/are the file(s) that is/are uploaded by the attacker.

ip.src==10.0.0.101 and frame contains "STOR"

In the above image we can see that the attacker has uploaded a file called shell.php.

The file appears suspicious, so let's read the content within the data.
Step 9: To view the content in the shell.php run the below command:

ftp-data
When you apply the "ftp-data" filter, Wireshark will display packets that are part of the data transfer process of FTP sessions. These packets typically contain the actual file data being transferred between the FTP client and server, rather than control information like commands and responses.

Step 10: Now follow the TCP Stream as shown in the image.


We can see that the attacker has uploaded a PHP reverse shell script to gain access to the machine via the web application.


Step 11: Attacker might has executed the shell.php to gain the shell. Use the following filter to see the HTTP communcation.

ip.src==10.0.0.101 and ip.dst==10.0.0.222 and http
The "http" filter, Wireshark will display only the packets that are part of HTTP communication.

Step 12: Follow the stream to check the Status as shown in the image.



In the above image we see that the Status 200 OK, this tells that the attacker has executed the shell and he might gained the access.

We need to see what are the commands that he executed.
Step 13: With the help of Step 9 we can understand that the attacker is listening on port 4444. So, let's apply the following fillter to check the estabishment of Reverseshell is success or fail.

tcp.port==4444 and ip.src == 10.0.0.101

Step 14: Follow the TCP Stream to see the executed commands.


These are the executed command by the attacker.


The lab is completed.

Conclusion
In this laboratory experiment, we analyzed network traffic using Wireshark and detected various malicious activities by an attacker. These activities included port scanning, determining whether brute force attacks occurred, identifying the compromised user, identifying the sensitive data that was stolen, uncovering any backdoor implementations, and ultimately, identifying command execution.