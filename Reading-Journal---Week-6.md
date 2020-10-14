# System Utilities
## Introduction
* System software used to maintain and manage different aspects of a computer, such as the programs or devices.
* Some are built into the operating system.
### Examples
* Searching for, managing, and viewing files
* Uninstalling programs
* Maintaining disks (defragment, cleaning, backing up, etc.)
* Security applications (antivirus, theft protection, etc.)
* Filtering content
* Compressing files
* General maintenance
## File Manager
* Everything related to managing files on a computer:
* Displaying and organizing files so that they can be easily accessed.
* Windows has "file explorers" to find content on a computer's file system.
## Search Utility
* Similar in nature to a search bar on an internet browser, the search utility uses the context you provide to find a specific file.
## Image Viewer
* Used to look at images and often can be used to edit photos which are stored on the computer.
## Disk Cleanup
* This utility searches for clutter on the disk which can be removed, whether it was a deleted file or an unnecessary one.
## Uninstaller
* Used to get rid of a program, and its use of program files. It takes these files off of the hard disk and files. Most OS's have an uninstaller.
## Disk Defragmenter
* Improves the access time to files by consolidating files which have been broken apart or fragmented.
## Backup and Restore Utilities
* Used to copy files or a disk onto another form of storage so that it is more protected from loss of information. Typically the copied information is compressed so that it doesn't use as much space. In order to access this information however, the files would need to be expanded again in order to be used properly.
## Screen Saver
* Acts as a timeout feature which turns on after periods of inactivity. Currently it is a helpful security and privacy feature, but was originally developed to prevent an old technology issue called "ghosting"
## Personal Firewall
* A security feature which searches for and stops unwanted access to a computer. It views all communications entering and leaving the computer, so that any potential threats can be seen.
## Antivirus Programs
* Used to mitigate the installation of bad programs onto the computer, by removing viruses located in any storage mediums or files.
## File Compression
* Used to make more room on a computer and enhance the performance as a result. By compressing files they can be uploaded and downloaded in less time. In order to use those files however, they need to be re-expanded to the original size, usually by using a program.
## Media Player
* Used to look at or listen to media on a device. Also may be used to organize and convert files, purchase and/or download other media, and transfer files.
# Advanced Windows
##  Computer Management Console
* Contains tools to manage the computer.
* Can be accessed on a Windows computer with "mmc" in the search bar.
* There are a few primary sections: System Tools, Storage, and Services Applications.
* Underneath these functions there are more utilities and tools to manage the computer.
## Managing Services and Applications
* There are often multiple options available, and commonly used are the Indexing Service, Services, WMI Control, and others.
* The Services option provides the user with all the services on that computer.
* Within this option the services can be controlled as long as it is as an administrator.
* This same section has a  "recovery" tab to determine the cause of a failure.
## Overview of the Windows Boot Process
* After powering on, the computer finds an OS. How an OS is accessed can be through different pathways.
###  Different boot methods:
1. Internal hard drive position or fixed disk
2. Optical Disk (ex. CD, DVD, etc.)
3. External Hard Drive (ex. USB, eSATA drive)
4. Network boot, which is a system booting from a shared image.
* System volume: a partition in the drive with necessary files to load the OS.
* Boot volume: partition/logical drive where the OS files are. (Can be on the same partition as the System volume)
* System files, or startup files, are the files which load the OS.
### Windows has four phases:
1. Preboot - the BIOS is in charge of finding the OS and letting it load
2. Windows boot manager finds and runs the Windows loader from within the appropriate partition.
3. Windows OS loader - the Windows kernel uses certain drivers, so those are loaded.
4. Windows OS kernel - loads more drivers, some services start, and some policies are put into place before the login is available to the user.
* An important note: different computers can be partitioned in a different manner, which means that it is not always consistent.
## Recovery Console
* The recovery console has a number of tools available to troubleshoot issues and restore information when possible.
* The System Restore tool is used to go back to a previous version or a system before an update which caused the system to stop booting.
* System Image Recovery is used to restore pieces of the hard drive via a backup source like a DVD or other hard drive.
* Startup Repair goes through system files and looks to fix broken files or files which have disappeared. It can be used more than one time if there is more than one issue.
* Command Prompt is accessible through the Recovery Console as well.
* Startup Settings has similar options to the Advanced Boot Options menu which is discussed in the following section.
* "Go Back to the Previous Build" is a limited time downgrade option to revert to a previous version of the OS.
* Windows Memory Diagnostics is used to look at RAM and see if that is what is causing the system to not boot. This should only have to happen once.
* The prompt "Invalid Boot Disk" should cause you to look for a proper OS, if there are any viruses, or that the BIOS settings are correctly configured.
* There are a few commands which are useful to use after use of the Startup Repair selection:
1. bootrec /fixmbr is a command which writes a usable version of the MBR to a partition.
2. bootrec /fixboot is used if the sector responsible for the boot is corrupted, or the sector was replaced with a non-Windows one, etc.
3. bootrec /scanos is used if the Windows OS is installed on a computer but it is not found on the Boot Manager page, and it looks through each disk for any version of Windows.
### System Restore
* A system may not boot following the installation of hard/software. Using System Restore reverts the system back to a usable point so that installation can be repeated or alternative solutions can be applied. 
* System Restore acts as a snapshot by backing up system files and is labelled as a _Restore Point_.
* On Windows 10 System Restore is disabled by default, and can be enabled by going into the System Protection tab under the System Control Panel.
1. Open _System Control Panel_, go into _System Protection_.
2. Go to _Protection Settings_ and look to see if the system drive (C:) is on in the _Protection_ section.
* If the System Restore is not on, it can be activated by doing the following:
1. Go into _System Protection_ in _Protection Settings_ and choose the system drive.
2. Hit _Configure_ and choose _Turn on System Protection_ and chose how much disk space may be used and then confirm.
## Advanced Boot Options/Startup Settings Menu
* Used to troubleshoot issues when Windows boots improperly. This offers the last config which was good, and repair and recovery tools.
* There are a number of safe modes available, debugging mode, the creation of logs while booting, repair tool access, and a Reboot option, among others.
* Safe mode is useful because it can make it easier to locate issues as there is less to browse through to locate issues. By eliminating variables, the search field for errors will shrink dramatically.
## System Configuration Utility
* Is also a command (msconfig), which is used to find issues regarding startup by isolating programs.
* The GUI version of the command is safer than working in a terminal because the risk of deleting a file or other issues is more difficult to do.
* The first tab, _General_, has a few startup selections which allow the computer to run all drivers and services or only the basic necessities.
* One of the options is called _Selective Startup_, which allows the user to customize the amount of items/services are loaded upon startup.
* The tab labelled _Boot_ is used to customize and control things such as the default OS used when booting the computer. There is an option titled _Safe Boot_ and it has multiple sub-options, such as starting with only the most important system services starting, or a number of filtered options. Examples include "Alternate Shell", "No GUI", and "OS Boot Information".
* The _Advanced Options_ selection within the _Boot_ tab controls how many processors and how much memory is used to boot a system.
* Other tabs include _Services_ and _Startup_, which can be helpful regarding boot problems. A good example is that a antivirus program runs as a service. By enabling and disabling services, issues can be better identified and it becomes easier to troubleshoot.
* The _Tools_ tab can make it easy to locate and launch a variety of the utilities on the computer like Event Viewer and Programs, etc.
## Task Manager
* Presents the user with apps in memory, apps which are currently running, and shows the usage of the CPU and details relating to the memory.
* In Windows the _Process_ tab displays the applications which are running at the time.
* The _Performance_ tab is responsible for displaying CPU utilization, disk usage, connectivity metrics, and things like Bluetooth, etc.
* The _App History_ is used to show how many resources are being used by individual applications.
* The _Startup_ tab is useful for seeing how different apps affect how long it takes for a computer to startup.
* _Users_ provides information about who is logged onto the computer and the resources that they are using.
* _Details_ provides more in-depth information regarding different running processes, and you can find the PID in this tab.
* Finally, _Services_ shows you what programs are either running or not, but there are subcategories which show the programs not listed on the initial tab.
# Guiding Questions:
## Pick one of these tools available in the System Management console (Task Scheduler, Event Viewer, Shared Folders). Do you think you would find it useful when doing your day-to-day computing tasks? Why or why not?
I believe that the Shared Folders tool is useful because it provides a way to troubleshoot if you have any issues accessing a certain file. I haven't used this feature before, however now that I know it's there I can see how there are times that it would be potentially useful and I will probably use it occasionally. I don't think any of these tools would necessarily be used on a daily basis by an average user, but if someone was working in IT or a computer related field I could see them using these tools with some frequency. 
## What is the usefulness of a tool like Windows Task Manager? Have you ever used this tool in the past, and for what purposes?
* Task manager is useful especially when facing issues or when you need to check the status of a app or service. You can identify if an app is using a large amount of CPU or memory, and this can be helpful when troubleshooting or just to figure out what is using more battery, etc. I have used this tool before to check if a service was running, before I learned how to do the same thing within the terminal.