# Lab 1 – Cyber Threat Intelligence (CTI) Report Mapping to MITRE ATT&CK

---

# Group Members

Adam Finkler

---

# Link to the Source CTI Report

https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf

# Short Attack Summary

The Equifax data breach was a large-scale cyberattack that occurred in 2017 against Equifax, one of the largest credit reporting agencies in the United States.
The attack was believed to have been performed by Chinese state-sponsored hackers.
The attackers exploited an unpatched vulnerability in the Apache Struts web application framework, allowing them to gain unauthorized access to Equifax’s internal systems.
As a result, sensitive personal information of approximately 147 million people was exposed, including names, Social Security numbers, birth dates, addresses, and driver’s license information. 
The breach was especially significant because of the enormous amount of highly sensitive financial and personal data that was stolen.
It also demonstrated serious failures in patch management and security monitoring.
The incident caused major financial losses, legal penalties, and severe reputational damage to Equifax, while affected users faced increased risks of identity theft and fraud.


---

# Attack Diagram / Sequence

<img width="1406" height="417" alt="image" src="https://github.com/user-attachments/assets/8a9cd5fc-6378-44dd-9f51-a67dd98e73d1" />




## Attack Flow

1. Initial access to the target
2. Exploitation of vulnerability
3. Internal reconnaissance
4. Privilege escalation
5. Data collection
6. Data exfiltration

## Att&ck mapping

Exploit Public-Facing Application (T1190)
Starting off the first count in the indictment for Computer Fraud Conspiracy, we’re given the specifics around the exploitation of Apache Struts. The alleged PLA members “exploited the Apache Struts vulnerability to upload to an Equifax web server multiple unauthorized web shells”. Of course, this Apache Struts vulnerability is CVE-2017-5638.
Mitigation advice: Software and services which are vulnerable to publicly available exploits are highly likely to be exploited by an attacker. Any service which is Internet-facing should be patched in a timely manner to prevent both targeted and opportunistic attacks. In cases where it is not possible to patch a service, an additional compensating control, such as IP whitelisting may need to be used.


Persistence
Web Shell (T1100)
Once the attackers gained their initial access via exploitation of the Apache Struts vulnerability, they were able to maintain persistence in the network by uploading several web shells to an Equifax web server.
Mitigation advice: Organizations should frequently audit account and group permissions to ensure that server management accounts do not overlap with accounts and permissions of users in the internal network that could be acquired through credential access and used to log into the web server and plant a web shell or pivot from the web server into the internal network. Additionally, public-facing web servers should be regularly patched to prevent access that could allow web shells to be uploaded.


Lateral movement
Remote File Copy (T1105)
Remotely copying files from the attacker controlled server to the Equifax web servers via the already established web shells.
Mitigation advice: Monitoring for the creation and transfer of files within a network, particularly over protocols like SSH, rsync, and SMB can help identify suspicious activity. Network intrusion detection and prevention systems can be used to identify and track malicious activity.



Privilege escalation
Valid Accounts (T1078)
While conducting their reconnaissance once initial access was gained to the Equifax web servers, attackers were able to find additional account usernames and passwords which allowed additional access to other Equifax back-end databases. From the indictment, it’s unclear if these accounts were the “admin:admin” credentials that were outlined in the previous GAO report, or additional credentials which were found stored within the systems.
Mitigation advice: Patching operating systems and applications to prevent privilege escalation is important, as well as limiting who has access to admin accounts. Privileged Identity Management (PIM) and Privileged Access Management solutions can provide added oversight to prevent accounts being misused and abused.

Collection
Data from Information Repositories (T1213)
After installing web shells within the Apache web server, attackers issued over 9,000 SQL commands to a back-end Equifax SQL server. The attackers first queried several different databases to determine the contents during their reconnaissance. At some point, the attackers located “a repository of names, addresses, social security numbers, and birth dates”.

Mitigation advice: Large amounts of unexpected SQL commands is another signal that something potentially suspicious is occurring. Monitoring of key servers to ensure that only specific commands are able to run and that the appropriate logging is in place to monitor PowerShell and other scripting activity is important. Monitoring account activity, including admin accounts, is important for uncovering anomalous and/or malicious behavior.


Exfiltration
Data Compressed (T1002), Exfiltration Over Alternative Protocol (T1048)
Once the PII was identified within Equifax’s back-end SQL server, the attackers “stored the stolen information in temporary files and divided the large data files into more manageable file sizes for transmission, and executed Hypertext Transfer Protocol (“HTTP”) commands to download the data files”.
Mitigation advice: Organizations can implement data loss prevention tools to block specific file types from leaving internal networks over unencrypted channels. Network firewalls can also be configured to only allow traffic to enter or exit from necessary ports.


Defense evasion
File Deletion (T1107), Indicator Removal on Host (T1070)
During the exfiltration, attackers “deleted the compressed files after exfiltrating the sensitive data”, and automatically deleted logs for servers used to issue commands to the Equifax systems and through which the compressed files flowed back to the attackers.
Detection advice (File Deletion): There is not a straightforward mitigation technique for the File deletion technique, however MITRE does provide some advice around detection. Monitoring for command-line deletion functions which correlate with binaries or other critical files is good practice. Additionally, monitoring for the existence of commonly used deletion tools not already on the system in question is useful.
Mitigation advice (Indicator Removal on Host): Encrypting event files locally and in transit could make it more difficult for attackers to identify where important system event logs are located. Additionally, automatically forward those event logs to a remote server or repository to prevent data manipulation from an attacker would ensure data resilience. Restricting access to those event files on the system itself also reduces the chance of their deletion.





Command and control
Commonly Used Port (T1043)
Throughout their campaign, the attackers “employed a variety of encrypted login protocols, including RDP and Secure Shell” to mask their communications through encrypted channels and common used protocols. In order to mask their access to the Equifax online dispute portal, the attackers used “existing encrypted communications channels within Equifax’s network to send queries and commands, which allowed them to blend in with normal network activity”.
Mitigation advice: Using network intrusion detection and prevention systems to identify specific adversary traffic can be used to mitigate activity at the network level. Additionally, configuring firewalls to block traffic which use common ports that associate to network protocols that may be unnecessary should be done.



##lessons to be learned

The code injection that was done due to a vulnerability in the app is not something that was new to me, however, what i have learned is how important developing software with a security mindset is, 
and i do not mean just safe inputs and updating libraries, i mean implementing concepts like the principle of least privilage, and developing your program like there is already a hacker in the system. 
in this case, if proper safety mechanisms were properly implemented, even though the hackers gained initial access, they would not have been able to escelate their priviliges and gain access to private sensetive data. 
