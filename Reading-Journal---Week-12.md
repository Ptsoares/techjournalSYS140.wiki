# CIA Triad
* 3D model broken into **Information Security Properties**, **Information States**, **Security Measures**.
* CIA stands for **Confidentiality, Integrity, and Availability** (These make up the information security properties).
* Information States is made up in processing and transmission, it is not static.
* Security Measures are provided by the organization to mitigate risk.
* For example, the security of discarded media.
* Note: Helpful graphics are found here for later reference: https://docs.google.com/document/d/1piYbweITc2wzraI-uYJP5AoU7C-kDvq8_s3rdL41dvI/edit 
# Internet Security
## Introduction
* A system shouldn't connect to the internet if it doesn't have anti-virus and anti-malware software, browser applications, and the Operating System.
* There are free versions of anti-virus, but need to ensure that they are legitimate and not a virus themselves. (Windows 10 has Windows Defender)
## Malware Removal
* Procedure for malware removal:
1. Identify symptoms, log actions performed.
2. Isolate the system, disconnect if from the network.
3. Notify personnel.
4. (In Windows) disable _System Restore_
5. Fix the infected system- it is a good idea to boot into safe mode and use a virus checker from there. Files might need to be deleted, they may be quarantined. If a .exe is quarantined, it may involve reinstallation. Test for proper operation and manually delete all quarantined files.
6. Schedule scans of antivirus and anti-malware, along with updates.
7. (In Windows) re-enable _System Restore_ (Create a new restore point)
8. Educate the user
## Digital Security Certificates
* Authenticates and secures information
* The Certificate Authority (CA) sends the certificate
* A digital certificate often contains a public key, information for the sender, and validity length.
* Close browsers if you end up visiting/ are redirected to a site which should be avoided.
## Firewalls
* Protects computers from the outside, and implements security policies.
* Can be either an application or hardware.
* Individual computers can use software, however networks benefit from hardware firewalls.
## Whitelists and Blacklists
* Whitelists are who are allowed through firewalls or onto a VPN.
* The blacklist is what users or sites are not allowed in, are blocked, essentially.
## DMZ
* Stands for Demilitarized Zone.
* Used to separate sensitive information from less secure connections (ex. IoT devices, customers accessing a business network)
*  Can be made by sandwiching between two firewalls.
# NAT/PAT
* NAT stands for Network Address Translation.
* Translates private IP addresses to public addresses which can be found on the internet.
* Port mapping allows for one combined public address which represents internal company hosts, by specifying port numbers.
* Port mapping is also known as Port Address Translation (PAT).
# Remote Access to Network Devices
* Working from home and while traveling has become a requirement for many. 
## Remote Access Protocols
* There are three common protocols to remotely access devices, which are as follows:
1. **RDP** stands for Remote Desktop Protocol and creates a remote connection from a computer to a remote computer.
2. **SSH** stands for Secure Shell, and uses port 22 to securely log into a remote network device.
3. **Telnet** uses port 23 to access a remote device on the network (ex. router, server, access point, etc.).
# Wireless Network Security Overview (Stop at "MAC Address Filtering")
* Security has been a concern because it was disabled by default when installing wireless networks. Wireless LAN's are now much more secure.
* Wireless access points (AP's) are meant to be located inconspicuously.
* data transmitted over air poses a security risk due to the vulnerability of data capture.
## Mobile Device Management (MDM)
* Enables technician to view and manage mobile devices.
* Commonly define OS requirements and password/security requirements.
## Wireless Security
* Most common options: WEP, WPA, WPA2, TKIP, AES
* Open authentication and data confidentiality are the basic mechanisms for wireless security.
* **Open Authentication** is what is used when no authentication is required
* **Shared Key Authentication** requires a key, a shared group of characters. (Not efficient on large networks)
* Shared key uses WEP (Wired Equivalent Policy)
* A better solution is to use EAP (Extensible Authentication Protocol), which is a server that holds valid usernames and passwords.
* WEP is vulnerable to hacking, but better than no encryption at all.
* WPA stands for Wi-fi Protected Access, and is an improvement on WEP.
### WPS
* WPS stands for Wi-fi Protected Startup, and configures a security key for a device. Can be done with a PIN, USB drive, button configuration, or NFC (Near Field Configuration)

# Guiding Questions:
Why would you boot into safe mode to run an antivirus scan?
* Safe mode only runs the most basic components of the computer, minimizing the risk of further damage, and it becomes easier to know that the antivirus being used is reliable.
Based on what you’ve learned about processes and how programs are managed in memory, is it a good idea or bad idea to restart a computer after a suspected infection?
* It is likely a bad idea to restart an infected computer, because it could damage or corrupt files stored on the computer. Although if you were to reboot in safe mode (see above) it would help identify the problem with lower risk.
What is the native antivirus tool for Windows?  How does it compare to other antivirus products?
* Windows Defender. This is a good basic antivirus tool, however because it is free it is very simple and does not have all of the features that accompany more expensive alternatives.