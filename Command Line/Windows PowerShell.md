# Windows PowerShell

- PowerShell is a powerful tool from Microsoft designed for task automation and configuration management.
- It combines a command-line interface and a scripting language built on the .NET framework.
- In programming, an **object** represents an item with **properties** (characteristics) and **methods** (actions). For example, a car object might have properties like Color, Model, and FuelLevel, and methods like Drive(), HonkHorn(), and Refuel().
- Similarly, in PowerShell, objects are fundamental units that encapsulate data and functionality, making it easier to manage and manipulate information. An object in PowerShell can contain file names, usernames or sizes as data (**properties**), and carry functions (**methods**) such as copying a file or stopping a process. 
Basic Syntax: Verb-Noun

-  PowerShell commands are known as cmdlets (pronounced command-lets)
- Cmdlets follow a consistent Verb-Noun naming convention. This structure makes it easy to understand what each cmdlet does. The Verb describes the action, and the Noun specifies the object on which action is performed. For example:
    - Get-Content: Retrieves (gets) the content of a file and displays it in the console.
    - Set-Location: Changes (sets) the current working directory.
   

**Basic Cmdlets**

- To list all available cmdlets, functions, aliases, and scripts that can be executed in the current PowerShell session, we can use Get-Command. It’s an essential tool for discovering what commands one can use.
- ![alt text](images/image.png)
- ![alt text](images/image-1.png)
- ![alt text](images/image-2.png)
- ![alt text](images/image-3.png)


**Where to Find and Download Cmdlets:**

- Another powerful feature of PowerShell is the possibility of extending its functionality by downloading additional cmdlets from online repositories.
- if we don’t know the exact name of the module, it can be useful to search for modules with a similar name. We can achieve this by filtering the Name property and appending a wildcard (*) to the module’s partial name
- ![alt text](images/image-4.png)
- ![alt text](images/image-5.png)

**Navigating the File System and Working with Files**

- ![alt text](images/image-6.png)
- ![alt text](images/image-7.png)
- ![alt text](images/image-8.png)
- ![alt text](images/image-9.png)

the Remove-Item cmdlet removes both directories and files, whereas in Windows CLI we have separate commands rmdir and del.
- ![alt text](images/image-10.png)

We can copy or move files and directories alike, using respectively Copy-Item (equivalent to copy) and Move-Item (equivalent to move).
- ![alt text](images/image-11.png)

we can use the Get-Content cmdlet, which works similarly to the type command in Command Prompt (or cat in Unix-like systems).
   
             
**Piping, Filtering, and Sorting Data:**

- **Piping** is a technique used in command-line environments that allows the output of one command to be used as the input for another.
- For example, if you want to get a list of files in a directory and then sort them by size, you could use the following command in PowerShell:
- ![alt text](images/image-12.png)
- To filter objects based on specified conditions, returning only those that meet the criteria, we can use the Where-Object cmdlet. For instance, to list only .txt files in a directory, we can use:
- ![alt text](images/image-13.png)
- The operator -eq
- The operator -eq (i.e. "**equal to**") is part of a set of **comparison operators** that are shared with other scripting languages (e.g. Bash, Python). To show the potentiality of the PowerShell's filtering, we have selected some of the most useful operators from that list:
    - -ne: "**not equal**".
    - -gt: "**greater than**".
    - -ge: "**greater than or equal to**".
    - -lt: "**less than**".
    - -le: "**less than or equal to**".
 
- ![alt text](images/image-14.png)
- ![alt text](images/image-15.png)

**System and Network Information:**
- ![alt text](images/image-16.png)
- ![alt text](images/image-17.png)
- ![alt text](images/image-18.png)
- ![alt text](images/image-19.png)
        
**Real-Time System Analysis:**
- ![alt text](images/image-20.png)
- ![alt text](images/image-21.png)
- ![alt text](images/image-22.png)
- ![alt text](images/image-23.png)
- ![alt text](images/image-24.png)

---

_@kayShahbaaz_