Objective
To scan my local network using Nmap in Windows, find open ports, identify services running on them, understand risks, and observe the Nmap scan using Wireshark.

How I Found My IP
I opened Command Prompt and typed:
ipconfig
From the IPv4 address, I identified my network range and scanned it using Nmap.

Nmap Command I Used
nmap -sS <network>/24
nmap -sS <network>/24 -oN scan_result.txt

Nmap Scan Results (My Actual Output)

Host identified: TP-Link device
MAC Address: BC:07:1D:97:10:61 (TP-Link Systems)

Open ports found:
22/tcp open ssh
23/tcp open telnet
53/tcp open domain
80/tcp open http
1900/tcp open upnp

Explanation of the Open Ports

Port 22 – SSH
Used for secure remote login.
Risk: If weak password or default credentials are used, attackers can take control of the device.

Port 23 – Telnet
Used for remote access.
Risk: Completely insecure because it sends usernames and passwords in plain text. Hackers can easily intercept it.

Port 53 – DNS
Used for converting domain names into IP addresses.
Risk: Can be targeted for DNS spoofing attacks.

Port 80 – HTTP
Used for web interface (usually router admin page).
Risk: If router admin page is exposed, attackers can attempt login or exploit vulnerabilities.

Port 1900 – UPnP (Universal Plug and Play)
Used for automatic device configuration on the network.
Risk: UPnP can expose internal ports to the outside world and is commonly abused by malware.

Wireshark Observations
During the scan, I saw:

SYN packets sent by Nmap

SYN/ACK packets from open ports

RST packets from closed ports

UPnP broadcast packets

DNS packets for port 53
This confirms that the services running on the device responded to my Nmap scan.

Security Risks Identified

SSH can be brute-forced.

Telnet is unsafe and should not be enabled.

DNS can be manipulated using spoofing attacks.

HTTP router page can be accessed if password is weak.

UPnP can expose internal devices to attack.

How to Fix These Risks

Disable Telnet (port 23).

Disable UPnP on the router.

Change router admin password to a strong one.

Disable remote access to the router.

Keep the router firmware updated.

Files Included
scan_result.txt
wireshark_notes.txt
screenshots folder for Nmap and Wireshark