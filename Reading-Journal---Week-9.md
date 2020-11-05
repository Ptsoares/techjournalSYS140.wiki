# System Utilities
## Introduction
* A utility program is maintenance software geared towards managing the computer and/or its programs and devices. 
* Many operating systems have this program built-in.
* A utility program is able to provide many different functions, such as cleaning and defragmenting disks and managing files, along with security operations, to name a few.
**See the week six reading journal entry on Systems Utilities for a breakdown of each feature**
# Networking Overview
* A plural number of devices which can communicate and share resources. They are divided according to the size and type of network.
* Personal Area Network (**PAN**): Peripherals such as a keyboard and mouse, TV's phones, laptops, and desktops among other close proximity devices which connect either in a wired or wireless format are examples of PAN.
* Local Area Network (**LAN**): A number of devices which share resources in a room/building, using a connection such as ethernet. Classroom computers are an example of LAN.
* Metropolitan Area Network (**MAN**): A localized connection of many LAN's within a city. Either uses a wireless connection or fiber-optic cables. College campuses which are connected within a city is an example.
* Wide Area Network (**WAN**): LAN's that are connected on a large scale, such as company buildings in different geographic areas.
* Wireless LAN (**WLAN**): Has an access point and wireless devices. This can be short range (Bluetooth) or a larger network. There are "Wireless Bridges" which connect devices in different buildings.
* Wireless WAN (**WWAN**): Wireless connections on a large geographic area, using multiple technologies.
* Wireless Mesh Network (**WMN**): Wireless connection that does not have traditional access points, used to move data between devices, including long distance.
# Network Topologies
* How a network is wired, the architecture of the network.
* Examples include Star, Extended Star, Hierarchical, Ring, Bus, and Mesh Topology.
## Ethernet Star Topology
* Each devices connects at a central point, like a Switch or Hub.
* Switches are more intelligent modes of data movement, because they are more efficient.
* Switches can be controlled and have an IP address, or they can be unmanaged and simply connect a network.
* Using a Star Topology makes it easy to identify where an issue is, because if only one system goes down it can be pinpointed, or if the whole network goes down, then it is likely the hub or switch point.
# The OSI Model
* International Organization for Standardization (ISO) created the **Open Systems Interconnect** (OSI). 
* Used for information transfer across a network, guide lining how media is arranged, how devices communicate with different languages, how devices contact each other,  how/when data gets transmitted, how data is sent to the proper device, and how to ensure data is properly received.
* OSI model breaks apart the concept of networking into distinct pieces for understanding.
* Layers are called: application, presentation, session, transport, network, data link, and physical.
* Different layers address the name of the information differently. At the physical level, it is bits, while at the data link layer it is called frame, and at the network level it is called packets.
* The bottom three layers perform delivery of data across the network, while the top four layers focus on data delivery that is accurate between computers and processes.
## Application
* Network services for software, firewalls are on the application layer.
## Presentation
* Responsible for the translation of characters.
## Session
* In charge of interaction and syncing of network devices.
## Transport
* Gives tools for sending data, like fixing errors.
## Network
* Determines the path between two networks. An example of this layer is routers. Data here is called a packet.
## Data Link
* Turns bits into frames, along with error control. An example of this layer is the MAC address.
## Physical
* Tells how bits are sent and received, what network media is used, how much voltage is used. A few examples on this layer are Hubs, Cables, and NIC's.
# The TCP/IP Model
* Network protocol: data communication language. Protocol suites are a number of protocols which work with each other.
* Transmission Control Protocol/Internet Protocol (**TCP/IP)** is the suite currently used.
* Also includes Dynamic Host Configuration Protocol (DHCP), File Transfer Protocol (FTP), and Hypertext Transfer Protocol (HTTP), among others.
* Uses 4 vs. 7 layers for simplicity.
## Application
* Format data specific for the purpose. (Same as first three layers of OSI)
## Transport
* Add port numbers to determine where data needs to be sent. The port numbers also make it easier when data comes back to return it to the proper window.
## Internet
* Or internetwork layer, focuses on adding the source and the IP address as an identifier, which is assigned to a NIC (either 32- or 128-bit).
## Network Access
* Provides how to format data depending on what type of network is used. MAC addresses are added here. The layer is responsible for determining the type of connector used, such as fiber or copper.
## Devices and respective OSI and TCP/IP model layers
* Routers, wired and wireless, are on the network layer for OSI and the internet layer for TCP/IP.
* Switch, wireless bridges, and wireless access points are in the data link and network access layers for the OSI and TCP/IP layers, respectively.
* Hub, wireless antennas, cables, and connectors fall under the physical and network access layers for the OSI and TCP/IP layers, respectively.
# Network Addressing
* Network adapters usually have both a MAC and IP address assigned to them. 
* MAC addresses are unique to every device on the network, and are a 48-bit number written in Hexadecimal. They are found on a chip on the NIC. A MAC address is a physical address.
* IP addresses are more organized and come in two types: v4 and v6. IPv4 is common on LAN's, and is a 32-bit number inside the parameters of a NIC. The IP address is used when multiple networks are connected and when connected to the internet. IP addresses use dots for notation.
* IPv6 are 128-bits in length, and use hexadecimal. They are written in chunks of four, and where there are three digits there is a zero which is omitted from the leftmost side. Double colons mean a string of zeroes has been omitted, but the double colons can only be used once in a IPv6 address.
* IPv6 can have a link-local address, which is used for communication within the same network.
* The IPv4 address has five classes, represented by the first five letters of the English alphabet. A-C are used for network devices, while D is for multicasting (ex. distributed video), and E is for experimentation. The classes have a specific table which make IP addresses easy to classify:
Class A = 0-127
Class B = 128-191
Class C = 192-223
* IP addresses have both private and public options. Private is for home/business, while public is seen on the internet.
* Private IP addresses have specific numbers associated with them, as follows:
Class A = 10.x.x.x, where x is between 0 and 255
Class B = 172.16.x.x where x is between 0 and 255
Class C = 192.168.x.x where x is between 0 and 255
# More IPv4 Addressing
* IP addresses have two major parts: the network number and host number.
* Network number is the part of the IP address that tells what network the computer is on.
* Host address or host number is the specific computer on a network. Host numbers must be unique on the same network in order to communicate.
* How many bits that are allocated to the network and host number is dictated by what class of IP address is used. 
* Class A uses the first number (first 8 bits) for the network, and the remaining three numbers (last 24 bits) for the host number.
* Class B uses the first two numbers for the network and the last two for the host.
* Class C uses the first three numbers for the network and the last number for the host.
* A broadcast address is an IP address used to communicate with all devices on the network, and uses 255 in the last octet number in the host name.
* The network cannot use zeroes in the last octet either because that is the network number.
## VLANs
* Another way to create networks (VLAN stands for virtual local area network).
* Method to make multiple networks in a single switch, such as connecting phones, PC's and a printer.
* The default for a switch configured with VLANs is all ports are VLAN 1 unless configured differently. Not all switches are VLAN configured.
* Benefits of VLANs: Separation of networks, easier application of security, and easier application of QoS (quality of service).
## Subnet Masks
* In addition to IP addresses, subnet masks need to be assigned to a computer. Name can be shortened to just "mask".
* Is a number used to determine which part of the IP address is for the network number and which is the host number.
* The table is as follows:
Class A = 255.0.0.0
Class B = 255.255.0.0
Class C = 255.255.255.0
* The 255 denotes a network number, while a 0 denotes a host number.
* There is another way to show a subnet mask, with a forward slash followed by a number. 
* The number is the number of consecutive ones in the subnet mask. Class A is /8, B is /16, and C is /24.
* Subnet masks which do not follow the standard class boundaries are called "classless inter-domain routing (CIDR) subnet masks.
* CIDR is used for allocating IP addresses based on the number of host addresses that are required for a network. 
* By using binary to decimal conversion, in 8-bit spacing of 1's, the CIDR notation can be converted to a traditional subnet mask notation.
# Network Troubleshooting
* A good first step is to figure out how many devices are affected. This can be done with the **ping** command.
### The PING Command
* Primarily used to check connectivity in different places around the network.
* Whether or not a ping is successful helps to narrow the search field so that there are fewer variables to choose from.
### What Resources Are Unavailable?
* When connectivity is an issue, using ping to troubleshoot is a good starting point.
* For example, if the ping of the default gateway and other devices on the same network come back positive, one can assume that the network device is properly configured.
### The IPCONFIG Command
* In Windows, ipconfig is the command used, while Linux and macOS use ifconfig. By adding /all after the initial command, the NIC's and MAC addresses can be viewed.
* Some troubleshooting: If a network device is not properly getting and IP address from the DHCP server, the command ipconfig /release followed by ipconfig /renew will hopefully solve the problem. 
* Another helpful note is to check and see if the IP address was manually configured, as there may be a duplicate which would cause issues.
### The TRACERT Command
* Displays the path which a packet takes through a network. This allows you to see where issues are occurring in a bigger network.
* TRACERT will also inform you of slow transfer speeds.
### The NSLOOKUP Command
* nslookup is useful for DNS troubleshooting. It provides you with domain names and accompanying IP addresses.
* If a site cannot be accessed by name but by IP address, it is typically a DNS issue.
* By inputting nslookup [url], you are given the IP of the site address.
* Sometimes the answer is to clear the DNS cache, which is done by entering: ipconfig /flushdns
* Clearing the DNS cache is helpful when the domain name associated with a device is not contacting the said device.
### The NET Command
* net is a versatile command which has many different uses, here are commonly used commands:
net help : Gives help regarding the net commands.
net computer : add/remove a computer from a Microsoft domain.
net config : Display information about the workstation service or server.
net share : add, remove, or see network share resource(s).
net start : begin a network service.
net stop : terminate a network service.
net use : for mapping drive letters to a network resource.
net user : manage user accounts.
net view : view network drives.
### The NETDOM Command
* Used for managing workstations within a domain. Input /? after the command to view different options.
* Below are common commands:
netdom add : add a workstation.
netdom join : join a workstation to a domain.
netdom remove : eliminate a workstation.
netdom renamecomputer : rename the computer and its respective domain account.
netdom reset : reset connection between a domain controller and a workstation.
netdom resetpwd : reset computer account password.
netdom verify : check the connection between a domain controller and a workstation.
## NIC Troubleshooting
* Begin by entering "ping localhost" which will test the NIC.
* Try pinging another device which shares the same network. If you succeed, the NIC, device, cable, switch/hub, and those same components on the other device are working.
* Try pinging the default gateway. If that works, the device is configured to communicate on the local network and potentially outside networks.
* Pinging a remote network will let you know that the device acting as a default gateway is working properly.
* Try tracert to check if the issue is located within the company or if it is external.
* Check status lights for a good physical connection on the NIC. Then check the lights on the hub/switch.
* If the lights are good, check the cables.
* If above fails, consider updating the device driver by purchasing a new one from the manufacturer.
* Check if the NIC has a IP address associated with it, and if there is, ensure there aren't duplicates.
* Ensure NIC is not disabled if using a mobile device.
* If the control panel of a desktop shows _limited connectivity_, or internet is unreachable, reboot the PC and/or router. 
* If using a wireless setup, ensure that the wireless NIC is not disabled similarly to the mobile example.
* With wired connections it is helpful to change a hub to a switch, if possible.
# Guiding Questions:
### How would you classify Champlain's network (for example, is it a PAN, LAN, or WAN)? Justify your answer.
I would classify Champlain as a wide area network (WAN), because it is larger than a local area network, because there are multiple buildings on the campus, and the lakeside campus and St. Paul Street dorms are on the same network, but they are not located in a close by vicinity. A Metropolitan Area Network may actually be a better description, because the network is spread out over Burlington. If I had to choose between the three options above however, I would choose the WAN.
### Between the OSI and TCP/IP Model, which one seems more useful for describing networks? Justify your answer.
TCP/IP seems to have more relevance in the field, because it it simplified and easier for people to understand. If the system is too complicated, it is not as useful for describing a network, because fewer people will understand the description at that point. By keeping it more straightforward, the information can be delivered in a concise manner which is easier for the average person to digest.
### Suppose Champlain College was given a Class A network ID for its network (i.e., it had 224 addresses to assign to computers).  Give one reason why this would be a good thing, and one reason why this might be a bad thing.
This would be a good thing, because with fewer addresses it would be a lot easier to detect if the IP was in the Champlain network or not. The severe downside, however, is that 224 addresses is most certainly not enough for the number of devices which have a Champlain network IP address, making it inefficient as another network would need to be made, possible separating different divisions or something.