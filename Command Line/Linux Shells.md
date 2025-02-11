# Linux Shells

- Most Linux distributions use Bash (Bourne Again Shell) as their default shell.
 
**Types of Linux Shells**

- Like the Command Prompt and PowerShell in Windows OS, Linux has different types of shells available,
- To see which shell you are using, type the following command:
- ![alt text](images/image-25.png)
- ![alt text](images/image-26.png)
- To switch between these shells, you can type the shell name that is present on your OS, 
- ![alt text](images/image-27.png)
-  if you want to permanently change your default shell, you can use the command: chsh -s /usr/bin/zsh
   

- Bash:
    - Before bash, some shells like sh, ksh, and csh had different capabilities. Bash came as an enhanced replacement for these shells, borrowing capabilities from all of them.
- Fish:
    -  it focuses more on user-friendliness than other shells
- Z Shell:
    - Z Shell (Zsh) is not installed by default in most Linux distributions.
    - It is considered a modern shell that combines the functionalities of some previous shells.   
   

**Shell Scripting and Components:**

- Unlike the other commands we type in the shell, we first need to create a file using any text editor for the script.
- The file must be named with an extension .sh, the default extension for bash scripts. 
- ![alt text](images/image-28.png)

- Shebang
    - Every script should start from shebang.
    - Shebang is a combination of some characters that are added at the beginning of a script, starting with #! followed by the name of the interpreter to use while executing the script
    - ![alt text](images/image-29.png)
    - ![alt text](images/image-30.png)

- To execute the script, we first need to make sure that the script has execution permissions
- ![alt text](images/image-31.png)
- Now that the script has execution permissions use ./ before the script name to execute it
- ![alt text](images/image-32.png)
   

**Loops:**

-  let’s write a loop that will display all numbers starting from 1 to 10 on the screen:
- ![alt text](images/image-33.png)
 
**Conditional Statements:**
- ![alt text](images/image-34.png)
   

The Locker Script excercise
- ![alt text](images/image-35.png)

---

_@kayShahbaaz_