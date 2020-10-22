For this assignment, you will be exploring graphical user interfaces, and how different pieces of
information can be displayed in different ways. (You’ll also discover that the Windows interface
is not as set in stone as you might think!)

# Part 0: VM Snapshot
If you haven’t taken a snapshot of your VM yet, you should do so to ensure you can also
revert back to the machine’s current state if you make a mistake and render your VM unusable.
You can find instructions for taking a snapshot here.
* Because I am using a VirtualBox VM, I navigated to the taskbar, clicked “Machine” then “Take Snapshot” and filled out the necessary fields.
Part 1: Explorer.exe
1.   Start up the Windows Virtual Machine that you created in class a few weeks ago.

2.   Open up Task Manager and locate the ‘Windows Explorer’ process. (You may have to click on ‘More Information’ at the bottom of the window to make it visible.) Right-click Windows Explorer and choose to end the task. Close Task Manager once this is done.

3.   Using your desktop computer (not your VM), take a screenshot of what happens after explorer.exe is stopped and Task Manager is closed.

4.   How do we get our desktop back?! Go to your VMWare window and choose ‘Send Ctrl-
Alt-Delete’ from the Player menu. This will bring up a screen to allow you to relaunch Task Manager.
* In the VM I completed the same process by navigating to “Input” then “Keyboard” and then “Insert Ctrl-Alt-Del”, then clicked on “Task Manager”.
5.   Once Task Manager is open again, go to the File menu and choose ‘Run new task.’ In the
window that pops up, type in ‘explorer.exe’.

6.   Your Windows interface should reappear. Phew!
Steps 5 and 6 worked properly in the exact same fashion as on VMware.
# Part 2: Rainmeter
7.   Open up a web browser in your VM and go to https://www.rainmeter.net. Download the ‘Final Version’ of the Rainmeter software, and then click on ‘Get Started’.

8.   Work through the first three pages of the ‘Getting Started’ tutorial (‘Getting Started’,
‘Setting Up’, and ‘Using Rainmeter’ (but do not exit Rainmeter as the very end!). This
should allow you to install Rainmeter on your VM and load and unload skins from your
Setup.

9.   Now for the fun part: Find an interesting (but PG) Rainmaker skin somewhere on the
Internet (Rainmaker offers some starting points, but Googling for specific themes can work) and install in on your VM. Using your desktop computer, take a screenshot of your cool new skin once it’s loaded.
Took a little digging, but eventually I was able to find a download which was a compatible file type.
# Part 3: Begone, Explorer.exe!
## WARNING: This part involves manually messing with the Windows registry. If you haven’t created a snapshot of your VM, do it before you start Part 3.

10. Click on the magnifying glass in the bottom-left of your VM and type in ‘regedit’. Open the Registry Editor application that pops up.

11. In the folders on the left side of the Registry Editor, navigate to Computer HKEY_LOCAL_MACHINE 
SOFTWARE 
Microsoft 
Windows NT 
CurrentVersion 
Winlogon. 
In the list of keys that appear on the right, double-click the Shell key and change the value from explorer.exe to the location of your Rainmeter installation (likely C:\Program Files\Rainmeter\rainmeter.exe).

12. Hit ‘OK’, close the Registry Editor, and reboot your VM.
Using your desktop computer, take a screenshot of your VM after it reboots and you log in (you should only see Rainmeter on your desktop).
On the first attempt I forgot to include a space between Program and Files and that left me with a completely black screen. After remedying the fix however, it worked as planned.
# Cleanup
## If you wish to revert back to Windows Explorer:
Send a Ctrl-Alt-Delete to your VM and start Task Manager.
- Go to File
- Run New Task, but start ‘regedit’ instead of explorer.exe to bring up
the Registry Editor.
- Repeat Step 11 from the lab, and change the value of Shell back to ‘explorer.exe’.
- Hit OK and then reboot the machine.
Your Windows desktop should reappear!
* Was able to revert back to Windows Desktop!