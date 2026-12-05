LAB 5: TryHackMe Vulnerable Machine

1. Target Information
Platform: TryHackMe
Target Name: EasyCTF
Target URL: https://tryhackme.com/room/easyctf
Difficulty: Easy
Operating System: Linux

2. Objective
The objective of this lab is to identify and demonstrate vulnerabilities in an intentionally vulnerable machine provided by TryHackMe. This activity helps improve practical cybersecurity skills, especially in reconnaissance, scanning, enumeration and vulnerability analysis.

3. Methodology
The following methodology was used to complete the lab:
1.	Reconnaissance: Collect basic information about the target machine.
2.	Scanning: Use Nmap to identify open ports and running services.
3.	Enumeration: Gather more detailed information about discovered services.
4.	Vulnerability Analysis: Analyse the collected information to identify possible security weaknesses.
5.	Exploitation: Demonstrate the identified vulnerability within the authorised lab environment.
6.	Post-exploitation: Examine the access and information obtained after exploitation.
7.	Flag Collection: Locate the required flag to confirm completion of the challenge.

4. Tools Used
•	TryHackMe: Provided the vulnerable machine and lab environment.
•	Linux: Used as the operating system to perform the lab activities.
•	OpenVPN: Used with the downloaded .ovpn configuration file to connect my Linux machine to the TryHackMe network.
•	Nmap: Used to scan the target machine and identify open ports and services.
•	Vim: Used as a text editor in Linux to create or edit files.

5. Step-by-Step Walkthrough
Step 1: Target Setup
First, I accessed the TryHackMe website and opened the EasyCTF room. I downloaded the OpenVPN configuration file provided by TryHackMe. Next, I used the configuration file to establish a VPN connection from my Linux machine to the TryHackMe network. After connecting successfully, I started the target machine and obtained its IP address.

 Step 2: Reconnaissance and Scanning
After establishing the VPN connection, I performed reconnaissance to collect information about the target machine. I used Nmap to scan the target IP address and identify open ports and running services. The scanning results helped me understand which services were available and required further investigation.
 
Step 3: Enumeration
Next, I performed enumeration based on the services discovered during the scanning process. This step involved gathering additional information about the target machine and its services. The information collected helped me understand the target's configuration and identify possible security weaknesses.
 
Step 4: Vulnerability Analysis
After completing enumeration, I analysed the collected information to identify possible vulnerabilities or security misconfigurations. These weaknesses could potentially allow unauthorised access to protected information or system resources.
 
Step 5: Exploitation
After identifying the possible weakness, I continued the challenge by demonstrating the vulnerability within the authorised TryHackMe environment. This allowed me to progress through the machine and verify the security weakness through the results obtained.
 
Step 6: Flag Collection
Finally, I reached the flag stage of the challenge. The following success message was obtained:
Flag / Success Message: G00d j0b, keep up!
This message indicated successful progress in the challenge.
 
6. Findings
Throughout this lab, I learned how to connect my Linux machine to the TryHackMe network using OpenVPN. I also gained experience performing reconnaissance, scanning and enumeration on a vulnerable Linux machine. Nmap helped identify open ports and running services, while further investigation helped me understand possible security weaknesses. The final success message indicated successful progress in the challenge.

7. Conclusion
In conclusion, the TryHackMe EasyCTF lab improved my understanding of vulnerability assessment and ethical penetration testing. I gained practical experience using Linux, OpenVPN, Nmap and Vim. I also learned how to establish a VPN connection, investigate network services and understand security weaknesses. All testing was performed within the authorised TryHackMe environment.

image here https://github.com/ameerafandi/TRYHACKME-VULNERABLEMACHINE.git
 
 
