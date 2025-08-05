Cyber Security Internship - Task 1: Scanning Local Network for Open Ports

Objective: Learn to discover open ports on devices in your local network to understand network exposure.

Tools I Used: Nmap: To perform the port scan.

Step to finish this task:

Step 1: Open CMD and type "ipconfig" to find the ip address

Step 2:I ran the following command in the terminal:

Nmap -sS 192.168.0.80 -oN scan_results.txt

Step 3: Make the folder that contains the scan_results.txt and readme file

step 4: push into the GitHub repo

The output was saved in a text file called scan_results.txt.

What I Found

Active Devices:

192.168.0.80

135/tcp  open  msrpc
139/tcp  open  netbios-ssn
445/tcp  open  microsoft-ds
1521/tcp open  oracle
2179/tcp open  vmrdp
8080/tcp open  http-proxy
8090/tcp open  opsmessaging
What's in This Repo

scan_results.txt: The actual output of the Nmap scan.
README.md: This documentation explaining what I did and what I learned.