# Windows Command Line

**Basic System Information:**

- Set
    - Before issuing commands, we should note that we can only issue the commands within the Windows Path. You can issue the command set to check your path from the command line.
- Ver
    - ver command to determine the operating system (OS) version
- Systeminfo
    - We can run the systeminfo command to list various information about the system such as OS information, system details, processor and memory
- Command pipe:
    - you can pipe it through more if the output is too long. Then, you can view it page after page by pressing the space bar button. To demonstrate this, try running driverquery and compare it with running driverquery | more
    

- Ipconfig
- Ipconfig /all
- Ping ip_addr
- Tracert ip_addr
- Nslookup url
- Netstat
    - Nestat -a displays all established connections and listening ports
    - Nestat -b shows the program associated with each listening port and established connection
    - Nestat -o reveals the process ID (PID) associated with the connection
    - Nestat -n uses a numerical form for addresses and port numbers
- We combine these four options and execute the netstat -abon command. The result is quite long
    
- cd
    - You can use cd without parameters to display the current drive and directory. It is the equivalent of asking the system, _where am I?_
- _Dir_
    - _You can view the child directories using dir._
    - you can use the following options with dir:
        - dir /a - Displays hidden and system files as well.
        - dir /s - Displays files in the current directory and all subdirectories.
- _Tree_
    - _You can type tree to visually represent the child directories and subdirectories._
- _Cd _target_dir, cd .._
    - _you can change to any directory by using the command cd target_directory_
    - _you can use cd .. to go up one level_
- _Mkdir, rmdir_
    - _To create a directory, use mkdir directory_name_
    - _To delete a directory, use rmdir directory_name_
- _Trype_
    - _You can easily view text files with the command type. This command will dump the contents of the text file on the screen_
- _Copy_
    - _he copy command allows you to copy files from one location to another_
- _Move_
    - _you can move files using the move command_
- _Del, erase_
    - _we can delete a file using del or erase._
- _Wild char *_
    - _We can use the wildcard character * to refer to multiple files. For example, copy *.md C:\Markdown will copy all files with the extension md to the directory C:\Markdown._
   

- _Tasklist_
    - _We can list the running processes using tasklist_
    - _You can check all available filters by displaying the help page using tasklist /?_
- _/FI_
    - _Let’s say that we want to search for tasks related to sshd.exe, we can do that with the command tasklist /FI "imagename eq sshd.exe"._
    - _Note that /FI is used to set the filter image name equals sshd.exe._
- Taskkill
    - we can terminate any task using taskkill /PID target_pid.
    - For example, if we want to kill the process with PID 4567, we would issue the command taskkill /PID 4567. 
- the most practical commands for accessing a networked system over the command line.
    - chkdsk: checks the file system and disk volumes for errors and bad sectors.
    - driverquery: displays a list of installed device drivers.
    - sfc /scannow: scans system files for corruption and repairs them if possible. - In this room, we used the command more in two ways:
    - Display text files: more file.txt
    - Pipe long output to view it page by page: some_command | more  
**Network Troubleshooting:**
    
**File and Disk Management:**
   

**Task and Process Management:**

---
_@kayShahbaaz_