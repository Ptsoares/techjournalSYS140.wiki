# Helpful Information regarding command prompt in Windows:
C:\> _tree c:\users\"user"\documents_ /f is a way to display the tree structure of the C: drive in the command prompt.

## Moving around the command prompt:
### cd
* By typing "cd" and then the directory which you would like to go to, the computer will change where you are.
### dir
* Lists all files and directories from where you are.
* "cd\." takes you to the root directory.
* "cd.." moves you back one directory.
* **Using "command_name /?" will provide you with possible options that can be used with the command**.
* By using "|more" after a command, it will show you only one page at a time.
### md
* Stands for "make directory" and happens wherever you are in the directory
* For example: "F:\>md F:\classes\CTS1133" would create the file in the F: drive because the full path name was included.
### rd
* Stands for "remove directory" and can only be used on empty directories.
* For example: "F:\>rd F:\classes\cts1133" would remove the directory
## More useful commands:
### del
* Used to delete a file.
* For example: "del homework1.docx" (this only works if within the same directory as the file you wish to delete)
* Note: cannot be used on directories
### type
* The _type_ command allows the user to read .txt and .bat files on the screen.
* It is recommended that the user uses "type readme.txt | more" so that it can be read one page at a time.
## Copying Files
* Commands include: copy, xcopy, robocopy.
* _copy_ simply duplicates the file.
* _xcopy_ copies and backs up files and directories.
* _robocopy_ copies a directory and all of its contents, subdirectories, and attributes.
* Copying is broken into parts separated by spaces: copy, "source", "destination".
## attrib Comand:
* Sets, removes, or shows attributes of a file or directory.