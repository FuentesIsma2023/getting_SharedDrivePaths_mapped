Mapped Drives & Security Group Reporter
This project includes a PowerShell script and a batch file to quickly generate a report of all mapped network drives on a user's machine, including their corresponding security groups and access permissions.

How it Works
The process is very simple:

Double-click the GSDM_Activator.bat file.

The batch file will execute the Getting_SD_Mapped.ps1 PowerShell script.

The script automatically checks for and sets the required execution policy.

It then scans the computer for all mapped shared drives.

For each drive, it retrieves the drive letter, path, and detailed access control lists (ACLs), which show the security groups and individual users with permissions.

All this information is saved into a plain text file named MappedDrives_SecurityGroups.txt on your desktop.

The report file will automatically open for you to view.

Important Note
Please do not change the names of the files for the script to work correctly.

The PowerShell script is named Getting_SD_Mapped.ps1.

The batch file is named GSDM_Activator.bat.

What the Output Looks Like
The generated text file provides a clear, formatted summary, including the drive letter, shared path, and a list of each security identity (user or group) with their specific permissions (e.g., Read, Write, FullControl).