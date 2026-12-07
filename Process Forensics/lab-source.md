Step 1: Open the lab link to access the ubuntu machine:

[Content Image](https://assets.ine.com/content/labs/cyber/newproc/ffbab7a1f266d3a65ecfed4f1cac0b93be34ffd7360f9e7b8a1fb5725edfb60f.jpg)

Step 2: Let's begin our hunt by displaying the active network connections and listening ports on the system. Open terminal and run the following command:

Command:
```
netstat -nalp
```
Here's a breakdown of the options used in this command:
- -n: Displays numerical addresses instead of resolving hostnames.
- -a: Shows both listening and non-listening (established) connections.
- -l: Displays listening ports.
- -p: Shows the process ID and the name of the program to which each socket belongs.
Among all this data that you're seeing, what should catch your eye is the process named y9 with a listening port, that we don't recognize.

[Content Image](https://assets.ine.com/content/labs/cyber/newproc/b644384a9822b68438f00deaf7bdb6dc194d499a067f40989ed40cbcc0fa0a80.jpg)

We have a weird process with process ID (PID) 501 listening on an open port 4444. (The PID may vary for you.)

Searching on the internet for the common usage of port 4444 will reveal that it is often associated with a range of activities related to computer security and hacking culture. Some common associations with Port 4444 include:
- Backdoors and Trojans: Malicious software or Trojans may use this port as a backdoor for unauthorized access to a system.
- Exploitation and Hacking Tools: Some hacking tools and exploits may use Port 4444 for communication or as a default listening port.
Reference: https://www.speedguide.net/port.php?port=4444

[Content Image](https://assets.ine.com/content/labs/cyber/newproc/3bc825e6e651219e854fcb0396e12fbfd1d1b5ebdee163d510ac3abb07db3efd.jpg)

While Port 4444 has these associations, the use of any port is not limited to specific activities. Legitimate services and applications may also use this port for various purposes. If you encounter activity on port 4444 on your network and are concerned about its legitimacy, it's recommended to investigate further to determine the specific application or service using the port.

Step 3: Let's investigate this process further. Run the following command to show a detailed information about the process. Make sure you replace \ with process ID that you see, in all the following steps. In the current case, the PID is 501.

Command:
```
ls -al /proc/<PID>
```

[Content Image](https://assets.ine.com/content/labs/cyber/newproc/c72d7ad6acfc3e842ca0658c95f20081e03bc448ce2f8b6ecde3a93711d14318.jpg)

We can observe a couple of strange things:
- The current working directory (cwd) is /tmp.
- The associated executable was in /tmp, but was deleted.
It is uncommon for legitimate system processes to operate from /tmp as their working directory. Many exploits operate from the /tmp and /dev/shm directories on Linux. These directories, being world-writable on most Linux systems, are commonly used by malware and exploits to deposit and execute their payloads. A process establishing itself in either /tmp or /dev/shm is suspicious. The fact that the associated executable (/tmp/y9) has been deleted but the process is still running indicates that the program was removed from the file system while it was still in use. This is often done by attackers to hide their activities.

Step 4: Next, run the following command to check the process owner and the start time:

Command:
```
ps -o pid,user,lstart,args -p <PID>
```

[Content Image](https://assets.ine.com/content/labs/cyber/newproc/4aac02d592a4c8ef66f3ea1cdd7a8477eaa699d4dd6a5416db1d2893b1436fbb.jpg)

The process is owned by the "root" user. Processes running as root have the ability to perform system-wide actions and given that we don't recognize this process is concerning. If you notice, the start time of the process closely aligns with the time when the system started. Even though during the system boot process, various system services and processes are initialized, but given the fact the we don't recognize this process that has suddenly popped up with the associated binary deleted and is listening on a suspicious port raises concerns. Maybe a malware designed to hide and start at system startup?

Step 5: Next, let's check the open file descriptors for the process:

Command:
```
ls -al /proc/<PID>/fd
```

[Content Image](https://assets.ine.com/content/labs/cyber/newproc/a4f9d4f2b9498b587c094cff991f5510b8e6b5393aa121067c8296cda3b28a49.jpg)

The listing shows four file descriptors (0, 1, 2, and 3), each represented as a symbolic link.
- 0 is typically the standard input (stdin), and in this case, it is linked to /dev/null, indicating that the process has no standard input.
- 1 is usually the standard output (stdout), and it is linked to a socket identified as socket:[21214].
- 2 is typically the standard error (stderr), and it is also linked to the same socket as stdout (socket:[21214]).
- 3 is linked to a different socket (socket:[20338]) which may be used for some specific purpose within the process.
This information confirms the communication channels used by the process, and it suggests that the process may interact with external systems over these sockets. It's a significant indicator of network activity, and in the context of malcious activities, we can expect remote command execution or other forms of unauthorized access over it.

Step 6: Another area that we can look into is the process map. It gives information about the associated memory regions and may help reveal hidden areas where the process is stashing data, or libraries that are malicious it is linked to.

Command:
```
cat /proc/<PID>/maps
```

[Content Image](https://assets.ine.com/content/labs/cyber/newproc/22bf8071fedf7be52ab446e813e8b2b00ef1e3811355848e8ebeaddfe8473af1.jpg)

The process shows the same deleted location and not a legitimate binary path.

Step 7: Next, let's look at the process stack trace using the following command:

Command:
```
cat /proc/<PID>/stack
```

[Content Image](https://assets.ine.com/content/labs/cyber/newproc/88d86a47128646340ed4360317ac7bf9cc80af16cba6a776040dad0f85e0c1df.jpg)

This stack trace indicates a sequence of kernel function calls made by the process. The accept() calls indicate that it is waiting for an inbound network connection. If the process was hiding its network port from netstat, you may still be able to see what it is doing here.

Let's sum up the evidences that we have so far:
- A suspicious processs with an open port generally associated with some rootkit, backdoor, trojan horse software and exploitation tools.
- Process operating out of /tmp directory, a common place for malware and exploits to drop their payloads there to run.
- Process exe points to a deleted binary location and not a legitimate binary path.
- Process maps file shows the same deleted location and not a legitimate binary path.
Step 8: Going forward, we know what we have is a suspicious process, but is it really malicious? To answer this, let's recover the deleted binary. It is easier to recover a deleted process binary in linux as long as the process is running. Use the following command to recover the deleted binary and save it with the name recovered_bin in the same /tmp folder:

Commands:
```
cp /proc/<PID>/exe /tmp/recovered_bin

cd /tmp
ls
```

[Content Image](https://assets.ine.com/content/labs/cyber/newproc/8e7a4e01a99c867290bf2c2bba851b2809d17e8e56e38d14c0c9fa37a4144c4c.jpg)

Step 9: Next, obtain the hash (sha1sum) of the recovered suspicious binary:

Command:
```
sha1sum /tmp/recovered_bin
```

[Content Image](https://assets.ine.com/content/labs/cyber/newproc/98c3519e41b1e43ec3ceda5161e00454c7d584acdea471076643daa65d67165e.jpg)

The sha1sum of the binary is bcec308ee87e006cae02ce4eb423fd1882e04e79.

Step 10: Now, head over to the following virustotal site and search for this hash:
- https://www.virustotal.com/gui/home/search

[Content Image](https://assets.ine.com/content/labs/cyber/newproc/9c56080fe4ff408bf41327e147f4b02a5c526ef86a37abb6961e9a04636a284d.jpg)

We got a hit! The binary is indeed malicious as flagged by many securtity vendors. Based on our current analysis, it appears to be some kind of a backdoor patiently awaiting a connection.

Check the details of the report:

[Content Image](https://assets.ine.com/content/labs/cyber/newproc/c059fbccac454fca92a1fe39078c55fe515248f665c66a8e13cf32b5669a2841.jpg)

This strengthens our analysis, indicating a high probability that it is a bind shell backdoor!
In this lab, we performed basic process forensics to identify a possible threat with a high probability of being a bind shell backdoor, a type of malicious software that provides unauthorized remote access to a system. It's essential to emphasize the cautionary principle that investigators should not hastily terminate a suspicious process without thorough investigation. Acting impulsively out of panic can result in the loss or destruction of valuable information crucial for understanding the nature and extent of the security threat. Instead, the recommended approach is to carefully document the observed behavior, gather relevant data, and leverage specialized tools to analyze the process in question.