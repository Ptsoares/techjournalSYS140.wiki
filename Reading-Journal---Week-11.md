# Security Policy
* Companies are not able to handle security very well in the work environment, especially when personal electronic devices are brought into work.
* Called "Bring your own device" or **BYOD**
* Management needs to identify what devices can be put onto a network, and which cannot, along with the resulting actions if improper devices are added.
* A **Security Policy** is a document or set of documents which contain the rules relating to technological security.
* A large threat to companies are **Non-compliant Systems**, which don't meet policy guidelines.
* The following are various common aspects of a Security Policy: Physical Access, Antivirus, AUP, Password Policy, Email Usage, Remote Access, and Emergency Procedures.
- Physical Access outlines who is allowed in and where they are allowed within a building, typically regarding key-card access to places like server rooms.
- The antivirus section dictates if one is required on devices, and accompanying details surrounding things such as updates and how to use.
- AUP, or Acceptable Use Policy, outlines what is considered appropriate for usage of information resources. Examples of this include Internet usage and Email. There are typically sections on how data can be used and reprimands for improper usage.
- The Password Policy provides information regarding the protection of passwords, and subjects such as required formatting or how frequently passwords need to be changed.
- Email Usage defines which person owns email which is on a company server, and gives details about backing up email, proper usage, how long information is stored, etc.
- Remote Access provides information about who is allowed to have remote access, what types are allowed, what resources can be accessed remotely, and security levels, etc.
- Emergency Procedures covers how to handle missing things, and what to do in the event of a natural disaster. Also explains who overrides security policy and authorizes access to someone.
* Often corporate security policies are created based on user profiles. Here requirements are formed, and enforcement of network access is covered.
# Physical Security
* One example is electronic key cards - part of an access control system, meaning there is software for controlling/monitoring the system.
* Key cards can be programmed and easily issued/revoked, as they can reprogram more easily than physically requesting a key be returned.
* Monitoring of access logs is far easier, and additional layers of control are possible.
* Lost key cards are not overly difficult to deactivate, and a new one can be issued.
* Another way to think about physical access is **Authentication**, to determine if a network device/person can access a network.
* Examples of authorization technology include: Smart Cards, Key fobs, RFID, Badge readers, security guards, security tokens, door looks, entry control rosters, biometric locks, TPM's, Cable locks, server locks, USB locks, mantraps, privacy screens, and tracking modules.
* Smart cards are ID-sized cards used to store data, and can be used with card readers.
* Key fobs are used for keyless entry.
* RFID stands for Radio Frequency ID, used for access and tracking of access to locked areas.
* A security token can also be called an authentication token, USB token, hardware token, or software token. Some examples of hardware tokens include smart cards, single use passwords, and Bluetooth tokens.
* Entry control rosters are lists of employees authorized to access a specific area.
* Biometric locks use physical features such as a finger, hand, eye, or face to allow access.
* TPM stands for "Trusted Platform Module" and is a microcontroller chip on a motherboard, which stores information and encryption keys.
* Mantraps are used to separate areas, typically unsecured ones from secure areas. They are useful in the prevention of tailgating.
* Tracking modules are used to recover lost devices and sometimes has remote data wiping available.
## Document Security
* Printed computer information should be properly secured and properly disposed of when no longer needed.
* Some companies require proof of destruction after a document is no longer needed.
## Authentication
* Proving who someone or some device is, through using something that someone has, knows, or is located at.
* Smart cards and security tokens are examples of two-factor authentication.
* Software tokens or soft tokens, are code generated through software, and delivered via text, email, phone, etc.
## Biometrics
* Authentication based on physical traits
* Biometrics can be more secure than a User/Pass combination as they are more difficult to bypass.
* Examples of Biometrics include: Fingerprint Reader, Facial Recognition, Hand Scanner, Retinal Scanner, and Voice Recognition.
* Biometrics are installed and maintained by computer and network support staff.
# Logical Security
* Protection through the use of software.
* Prominent examples are Antivirus/anti-malware, and Firewalls.
* User authentication and strong passwords improve security.
* Implementing Directory permissions allows shared data to only be seen and manipulated by specific people.
* VPN (Virtual Private Network) is secure connection across a network such as the internet to a remote location.
* DLP (Data Loss Prevention) prevents corporate data from being sent outside of the network.
* Ports on servers and devices can be disabled to prevent unauthorized access.
* Access Control Lists (ACL's are security rules which dictate the flow of traffic in and out of a device, and the types of packets doing so.
* Port Security is a way to prevent unwanted use of physical ports by checking the connected device's MAC address and shutting a port down if the MAC address is not supported.
* Email filtering allows security rules to sort and scan mail that is both inbound and outbound. It can also delete potentially harmful or malicious emails.
* Trusted vs. Untrusted Sources: Security software which tells the user if a site or downloaded file is trustworthy.
## Password Security
* The complexity of passwords is necessary for them to be strong.
* user ID and password options: 
1. Local - created and maintained on the local PC
2. HomeGroup password that is used on all Windows HomeGroup computers
3. An ID and Password for a computer that is part of a domain and the user ID and password are made, held, and maintained on a centralized network server.
4. PIN's
5. Microsoft Account Password 
* Frequent password changes may lead to weaker passwords being used or passwords being written down.
* A solution is to use a password manager, available on the PC or a USB drive, mobile app, or web browser plug-in for local or remote storage of passwords. Make sure the passwords are encrypted if stored remotely.
# End-User Education
## Security Threats and Vulnerabilities
* Malware is software designed to damage a computer.
* Allowing users to bring their own devices to work increases the risk of introducing malware into the network.
1. Spyware - collects information through monitoring of computer activity. Can lead to identity theft and pop-ups.
2. Virus - attaches itself to an installed program and does something harmful, such as changing file permissions, prevent booting, run more slowly, etc.
3. Worm - Spreads to other devices (may do something suspicious, but also may not).
4. Trojan - Software disguised as a legitimate program to gain access to a device.
5. Rootkit - Gains administrator access to the OS. To see if a rootkit is installed, check for unknown processes.
6. Ransomware - Restricts access to a device until money is paid to regain access.
7. Keylogger - Records keystrokes entered to try and collect user ID and passwords.
8. Botnet - Software that spreads from one hacked device to another and is controlled by someone else.
* Virus Symptoms: Computer doesn't boot, applications don't load, hard drive space is reduced, files are missing, etc.
## Social Engineering
* Tricking people into disclosing information, such as corporate knowledge.
* An example of social engineering is impersonation.
## Phishing
* Type of social engineering designed to get information by using Email messages.
* Attacks typically target information such as ATM/Debit/Credit card numbers, PIN's, SSN's, bank account numbers, and security information such as home address or phone number.
* Browsers sometimes have phishing filters to warn users if they attempt to enter a known phishing site, or a site with phishing characteristics.
* Spear phishing is targeted phishing, when the attacker has information about you.
## Security Attacks
* Attacks can come from outside or within corporate networks.
* Various Network attacks are as follows:
1. Access - Attack which uses multiple dictionaries to gain access to accounts, databases, servers, or network devices.
2. Backdoor - a.k.a. a trapdoor, is a program used to bypass security and/or authentication.
3. Botnet - Software which moves from one hacked device to another.
4. Brute force - Repeated attempts to check all possible key combinations to gain access.
5. Dictionary - brute-force style attack to try and determine a password or decryption key by using words in a dictionary.
6. DoS (Denial of Service) - String of data intended to overload a firewall, router, switch, server, access point, or computer in an attempt to deny service to other network devices.
7. DDoS (Distributed Denial of Service) - A group of infected computers doing the above.
8. Man-in-the-middle (MITM) - Insertion of a device between the sender and receiver to receive the traffic. Commonly are simulated access points, DHCP servers, or default gateways.
9. Rainbow table - Obtaining a password through a table which has previously found hash values used to encrypt a password.
10. Reconnaissance - Attempting to gather information before launching an attack. Includes port scanners, pings, and packet-sniffing programs.
11. Replay - Valid network message is re-sent in an attempt to get logon information.
12. Smurf - Uses Internet Control Message Protocol to ping network traffic to a device to deny the device network access.
13. Spoofing - Sending a Ethernet frame with a fake MAC address to cause other devices to send traffic to a bad device.
14. TCP/IP hijacking - A stolen IP address is used to gain access/authorization from a network.
15. Vulnerability scanner - Software used to find weaknesses including open ports, outdated antivirus, unpatched OS, etc.
16. Zero day - Taking advantage of a vulnerability in a software application that is found by hackers before the developer.
17. Zombie - Hacked device under the control of someone else or carries out bad tasks.
# Permissions
## Share Permissions
* Provide or limit access to data on a network.
* How to share a folder in _File Explorer_: Right click the folder and hit "Give access to", then the name, and hit "Add". 
* Permissions are set by clicking _Advanced Sharing_, then _Permissions_, and there are checkboxes which provide individual permissions.
* Types of permissions: Full Control, Change, and Read.
* Full Control: Users can change the permissions, take ownership of files, and do everything in the _change_ permission.
* Change: Users can add new subfolders, add files to a folder, change data, add data, delete files and folders, and do everything in read.
* Read: Users can view the file and folder names and attributes, and open files and execute scripts.
* Principle of least privilege: Try to give as little as possible to minimize risk to hard drive and company.
## NTFS Permissions
* Permission options on NTFS partitions are: Full Control, Modify, Read & Execute, List Folder Contents, Read, and Write.
* Permissions are inherited to files within files, meaning they hold the same permissions as the parent file.
* Copies of folders will inherit the permissions of where they are moved to.
* Objects lose all permissions when moved to a different file system.
* Effective Permissions: final permissions given to a user in a particular resource.
* Sharing folders across a network: Folder permissions are cumulative
* When both NTFS and shared folder permissions are used, the most restrictive of the two is the effective permission.
# Protecting the Operating System and Data
## Introduction
Steps to protect the OS and data:
1. Use the NTFS file system.
2. Have good patch and update management.
3. Have an alternative boot source.
4. Install up to date antivirus software.
5. Encrypt sensitive data.
6. Put OS files and data files on separate hard drive partitions (optional).
7. Virtual machines require the same security as their host machine.
8. Disable file and print sharing when able to.
9. Create hidden shared folders by adding a dollar sign "$" to the end of a share name.
10. Use the System Restore program to control restore points before proceeding to install new hardware or software
11. Disable ports through the BIOS/UEFI settings.
## Backup/Restore
* Should be included in a disaster prevention plan.
* Routinely backup data, it is often more valuable than the hardware itself.
* Make a backup of "Critical Applications"
* Local storage methods such as CD's, DVD's, external hard drives, and thumb drives are common.
* Cloud storage can sometimes be a security concern.
* Types of backups: Full, Incremental, and Differential: all files, vs all files that have changed, vs all files that have changed, but doesn't register them as backed up afterwards.
* Another type of backup is an image level backup, which backs up the entire drive to one file.
* Windows does not have extensive file recovery utilities.
* In the corporate environment, centralized storage is common for the regularity involved for backups.
## Account Recovery Options
* Information needs to be documented about accounts to provide vendors before issues occur. This includes:
1. Computer or device make, model, year of purchase, and warranty length. 
2. Names, IP addresses, and the backup configurations of the infrastructure devices.
3. Firewall Rules
4. Domain Settings
5. Account Names and passwords for the network infrastructure devices, network admins, email, and internet provider settings.
6. BIOS passwords
7. Software license keys, information, applications, versions, and purchase agreements.
# Guided Questions:
* Which form of multifactor authentication could be implemented on Skiff 100 computers to prevent someone from being able to login if they stole credentials? (Refer back to Table 18.1) Why did you choose those options?

If a security token was used in tandem to a user ID and password, it would make it a lot more difficult to get onto a device with only one of the two factor authentication tools. I chose this option because although I think that Biometrics are the most effective, they are quite expensive, so this is a good second choice.

* Under “LOGICAL SECURITY,” imagine you are working for a mom and pop convenience store and they have no security controls in place. Which would you implement from most urgent to least urgent?  Provide a narrative that explains your choice (eg. instead of explaining each one, write a short-paragraph that explains your choices.)

I would prioritize the direct security procedures before worrying about the components which are more readily associated with a larger business, as the corporate network is far larger and widespread than a local business model. With this logic, I would prioritize the implementation of Multifactor Authentication and user authentication/strong passwords immediately, and then probably the antivirus software, and then maybe the data loss prevention. These are all localized security precautions which fit the context of the business fairly accurately, and I would argue are more important than the other aspects on the list solely because of the context of the situation.
