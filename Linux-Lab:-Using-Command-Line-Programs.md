# Summary:
Inside of the Linux virtual machine, the function of the manual pages, sudo command, and grep command are covered. These are useful tools which can be used to troubleshoot certain issues by either getting more information on a command, access admin content without a new terminal window, or simplify results.
# Troubleshooting Notes:
* Had issues with the second part of the lab, using the _sudo_ command. I was continuing to receive "permission denied" even when using what was considered the correct example, this was remedied by searching for a solution online, which I found on askubuntu: https://askubuntu.com/questions/230476/how-to-solve-permission-denied-when-using-sudo-with-redirection-in-bash (This had me change to the root user in order to execute the redirect function.)
# How to use _man_, _sudo_, and _grep_ Commands:
## _man_:
* _man_ is used to view the manual pages surrounding a command, explaining what a command can be used for.
* This is done by using "**man <command>**" within the terminal.
## _sudo_:
* Used to execute a command as another user (often the root user or admin).
* This is done by using "**sudo <command>**" within the terminal.
## _grep_:
* The _grep_ command is a program used to search for words within a provided input. (Can be linked with the pipe (|) operator)
* an example of this is **cat /etc/hosts | grep localhost**