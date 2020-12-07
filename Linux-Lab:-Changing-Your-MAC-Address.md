# Lab Summary:
* This lab demonstrates how it is possible to change the MAC address on a virtual machine or USB stick, because it is software reliant as opposed to hardware.
# Troubleshooting Notes:
* I did not encounter any major issues within the lab. I reread the directions after encountering an error, and resolved the issue by fixing a typo.
# How to install programs from a command-line terminal in Linux:
In order to install programs from within the linux terminal, "apt install <program>" is used.
* This often requires root or _sudo_ privileges.
# How to use the _macchanger_ command:
The _macchanger_ command involves first installing the program onto the computer, using the above method, and then referencing the "ip addr" command for the network address and MAC address information necessary to change the MAC address. (Note that the _sudo_ command or root privileges are necessary)
* By inputting "macchanger --help" you are provided a listing of the formatting used to navigate the program.
* As shown on the help page, "macchanger -s <name of interface>" will provide you with the current information.
* To change this, you would use "macchanger -m XX:XX:XX:YY:YY:YY <name of interface>" to adjust the MAC address (Replace the X's and Y's with the relevant characters and integers)
* Finally, confirm the change by again using "macchanger -s <name of interface>"

