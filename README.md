🚀 Full Penetration Test Walkthrough (192.168.175.129) - tested lab machine metasploitable2 

This outlines the process followed to identify critical vulnerabilities and achieve root-level compromise of the target system.

Phase 1: Host & Service Discovery (Nmap)
The initial phase confirms the host is active and maps its network services.

Check Host Status (Ping): The process started by using the ping command to confirm the target IP, 192.168.175.129, was reachable and online.

Basic Host Discovery: Used nmap -sn to confirm the host is up and retrieve its MAC address, identifying it as a VMware virtual machine.

Port Scan: Ran a basic Nmap scan (-Pn) to identify all open ports. This revealed services like FTP (21), SSH (22), HTTP (80), MySQL (3306), and PostgreSQL (5432).

Service Versioning: Used nmap -sV to get the exact version numbers of the running services. The key find was vsftpd 2.3.4 on port 21.

OS Detection: Used nmap -O to determine the operating system, identifying it as an old version of Linux Kernel 2.6.x.

Aggressive & NSE Scan: Used the aggressive scan (-A) to automatically run version detection and default NSE scripts. This confirmed vsftpd 2.3.4 and, crucially, revealed that Anonymous FTP login was allowed (ftp-anon).

Web Server Details: Used nmap --script http-headers to confirm the web server is running Apache 2.2.8 with PHP 5.2.4, both highly outdated versions.

Phase 2: Vulnerability Analysis & Web Enumeration (Gobuster)
The priority shifted to analyzing the critical vsftpd vulnerability and enumerating the web application.

Gobuster Directory Scan: Ran gobuster dir to scan the web server (Port 80) for hidden directories and files, discovering paths like /phpmyadmin and /twiki.

Exploit Identification: Based on the service version, a search on the Exploit-DB confirmed the existence of a public exploit for the vsftpd 2.3.4 Backdoor Command Execution vulnerability.

Metasploit Confirmation: Launched msfconsole and searched for the exploit, confirming that a reliable module (exploit/unix/ftp/vsftpd_234_backdoor) with an "excellent" rank was available.

Phase 3: Exploitation (Metasploit)
The final phase used the Metasploit Framework to compromise the target via the identified backdoor.

Start Metasploit: Launched the console using msfconsole.

Select Exploit: Used the command use exploit/unix/ftp/vsftpd_234_backdoor (or use 0) to load the specific attack module.

Set Target: Set the target IP address using set RHOST 192.168.175.29. The required RPORT (Port 21) was already set by default.

Execute Exploit: Ran the module using the run command.

Root Compromise: The exploit successfully triggered the backdoor, which opened a shell session. The command whoami confirmed root privileges were obtained.
