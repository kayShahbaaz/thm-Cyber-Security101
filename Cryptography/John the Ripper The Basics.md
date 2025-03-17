# John the Ripper The Basics

- John the Ripper is a well-known, well-loved, and versatile hash-cracking tool.
- It combines a fast cracking speed with an extraordinary range of compatible hash types.
- Upon the completion of this room, you learn about using John for:
    - Cracking Windows authentication hashes
    - Crack /etc/shadow hashes
    - Cracking password-protected Zip files
    - Cracking password-protected RAR files
    - Cracking SSH keys
    
Basic Terms:  
What Makes Hashes Secure?

- it is easy to calculate the hash value of a given input; however, it is a hard problem to find the original input given the hash value.
- In simple terms, a hard problem quickly becomes computationally infeasible in computer science. This computational problem has its roots in mathematics as P vs NP.
- In computer science, P and NP are two classes of problems that help us understand the efficiency of algorithms:
    - **P (Polynomial Time)**: Class P covers the problems whose solution can be found in polynomial time. Consider sorting a list in increasing order. The longer the list, the longer it would take to sort; however, the increase in time is not exponential.
    - **NP (Non-deterministic Polynomial Time)**: Problems in the class NP are those for which a given solution can be checked quickly, even though finding the solution itself might be hard. In fact, we don’t know if there is a fast algorithm to find the solution in the first place.
- the algorithm to hash the value will be “P” and can, therefore, be calculated reasonably.
- However, an “un-hashing” algorithm would be “NP” and intractable to solve, meaning that it cannot be computed in a reasonable time using standard computers.
 
Where John Comes in:

- Even though the algorithm is not feasibly reversible, that doesn’t mean cracking the hashes is impossible. 
-  John the Ripper, or John as it’s commonly shortened, is a tool for conducting fast brute force attacks on various hash types.
- This room will focus on the most popular extended version of John the Ripper, **Jumbo John**.
   

Setting Up Your System:

- Throughout the tasks of this room, we will be using the following :
    - The “Jumbo John” version of John the Ripper
    - The RockYou password list
- You can also access the virtual machine using SSH at the IP address MACHINE_IP using the following credentials:
    - Username: user
    - Password: Tryhackme123!
    
Cracking Basic Hashes:

- John Basic Syntax:
    - john [options] [file path]
        - john: Invokes the John the Ripper program
        - [options]: Specifies the options you want to use
        - [file path]: The file containing the hash you’re trying to crack; if it’s in the same directory, you won’t need to name a path, just the file.
 
Automatic Cracking:

- John has built-in features to detect what type of hash it’s being given and to select appropriate rules and formats to crack it for you; this isn’t always the best idea as it can be unreliable, but if you can’t identify what hash type you’re working with and want to try cracking it, it can be a good option!
- To do this, we use the following syntax:
- john --wordlist=[path to wordlist] [path to file]
    - --wordlist=: Specifies using wordlist mode, reading from the file that you supply in the provided path
    - [path to wordlist]: The path to the wordlist you’re using, as described in the previous task
    - **Example:** john --wordlist=/usr/share/wordlists/rockyou.txt hash_to_crack.txt
 
Identifying Hashes:

- There are multiple ways to do this, such as using an online hash identifier like [this site](https://hashes.com/en/tools/hash_identifier) (Hashes.com)
- I like to use a tool called [hash-identifier](https://gitlab.com/kalilinux/packages/hash-identifier/-/tree/kali/master),  tell you what different types of hashes, giving you more options if the first one fails.
- To use hash-identifier, you can use wget or curl to download the Python file hash-id.py from its GitLab [page](https://gitlab.com/kalilinux/packages/hash-identifier/-/raw/kali/master/hash-id.py).
- Then, launch it with python3 hash-id.py and enter the hash you’re trying to identify.
- It will give you a list of the most probable formats. These two steps are shown in the terminal below.
- ![alt text](images/image-15.png)
 
Format-Specific Cracking:

- Once you have identified the hash that you’re dealing with, you can tell John to use it while cracking the provided hash using the following syntax:
    - --format=: This is the flag to tell John that you’re giving it a hash of a specific format and to use the following format to crack it
    - [format]: The format that the hash is in
- Example: john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt hash_to_crack.txt

john --format=[format] --wordlist=[path to wordlist] [path to file]
 
**A Note on Formats:**

- When you tell John to use formats, if you’re dealing with a standard hash type, e.g. md5 as in the example above, you have to prefix it with raw- to tell John you’re just dealing with a standard hash type, though this doesn’t always apply.
- To check if you need to add the prefix or not, you can list all of John’s formats using john --list=formats and either check manually or grep for your hash type using something like john --list=formats | grep -iF "md5".
      

Cracking Windows Authentication Hashes:

- Authentication hashes are the hashed versions of passwords stored by operating systems; it is sometimes possible to crack them using our brute-force methods.
- To get your hands on these hashes, you must often already be a privileged user, so we will explain some of the hashes we plan on cracking as we attempt them**.**
 
NTHash / NTLM:

- NThash is the hash format modern Windows operating system machines use to store user and service passwords.
- It’s also commonly referred to as NTLM, which references the previous version of Windows format for hashing passwords known as LM, thus NT/LM.
- In Windows, SAM (Security Account Manager) is used to store user account information, including usernames and hashed passwords.
- You can acquire NTHash/NTLM hashes by dumping the SAM database on a Windows machine, using a tool like Mimikatz, or using the Active Directory database: NTDS.dit.
- You may not have to crack the hash to continue privilege escalation, as you can often conduct a “pass the hash” attack instead, but sometimes, hash cracking is a viable option if there is a weak password policy.
    
Cracking /etc/shadow Hashes:  
Cracking Hashes from /etc/shadow:

- The /etc/shadow file is the file on Linux machines where password hashes are stored.
- It also stores other information, such as the date of last password change and password expiration information.
-  It contains one entry per line for each user or user account of the system.
- This file is usually only accessible by the root user, so you must have sufficient privileges to access the hashes.
- However, if you do, there is a chance that you will be able to crack some of the hashes.
 
Unshadowing:

- John can be very particular about the formats it needs data in to be able to work with it; for this reason, to crack /etc/shadow passwords, you must combine it with the /etc/passwd file for John to understand the data it’s being given.
- To do this, we use a tool built into the John suite of tools called unshadow.
- The basic syntax of unshadow is as follows:
    - unshadow: Invokes the unshadow tool
    - [path to passwd]: The file that contains the copy of the /etc/passwd file you’ve taken from the target machine
    - [path to shadow]: The file that contains the copy of the /etc/shadow file you’ve taken from the target machine
- Example: unshadow local_passwd local_shadow \> unshadowed.txt

unshadow [path to passwd] [path to shadow]
 
**Note on the files**

- When using unshadow, you can either use the entire /etc/passwd and /etc/shadow files, assuming you have them available, or you can use the relevant line from each.
   

Cracking:

- We can then feed the output from unshadow, in our example use case called unshadowed.txt, directly into John.
- We should not need to specify a mode here as we have made the input specifically for John; however, in some cases, you will need to specify the format as we have done previously using: --format=sha512crypt.

john --wordlist=/usr/share/wordlists/rockyou.txt --format=sha512crypt unshadowed.txt
    
Single Crack Mode:

- So far, we’ve been using John’s wordlist mode to brute-force simple and not-so-simple hashes.
- But John also has another mode, called the **Single Crack** mode.
- In this mode, John uses only the information provided in the username to try and work out possible passwords heuristically by slightly changing the letters and numbers contained within the username.
 
Word Mangling:

- The best way to explain Single Crack mode and word mangling is to go through an example:
- Consider the username “Markus”.
- Some possible passwords could be:
    - Markus1, Markus2, Markus3 (etc.)
    - MArkus, MARkus, MARKus (etc.)
    - Markus!, Markus$, Markus* (etc.)
- This technique is called word mangling.
- John is building its dictionary based on the information it has been fed and uses a set of rules called “mangling rules,” which define how it can mutate the word it started with
 
GECOS:

- John’s implementation of word mangling also features compatibility with the GECOS field of the UNIX operating system, as well as other UNIX-like operating systems such as Linux.
- GECOS stands for General Electric Comprehensive Operating System.
- In the last task, we looked at the entries for both /etc/shadow and /etc/passwd. Looking closely, you will notice that the fields are separated by a colon :. The fifth field in the user account record is the GECOS field. It stores general information about the user, such as the user’s full name, office number, and telephone number, among other things.
- John can take information stored in those records, such as full name and home directory name, to add to the wordlist it generates when cracking /etc/shadow hashes with single crack mode.
 
Using Single Crack Mode:

- To use single crack mode, we use roughly the same syntax that we’ve used so far; for example, if we wanted to crack the password of the user named “Mike”, using the single mode, we’d use:
    - --single: This flag lets John know you want to use the single hash-cracking mode
    - --format=[format]: As always, it is vital to identify the proper format.
- Example: john --single --format=raw-sha256 hashes.txt

john --single --format=[format] [path to file]
 
**A Note on File Formats in Single Crack Mode:**

- If you’re cracking hashes in single crack mode, you need to change the file format that you’re feeding John for it to understand what data to create a wordlist from.
- You do this by prepending the hash with the username that the hash belongs to, so according to the above example, we would change the file hashes.txt

**From** 1efee03cdcb96d90ad48ccc7b8666033  
**To** mike:1efee03cdcb96d90ad48ccc7b8666033
    
Custom Rules:

- you can define your rules, which John will use to create passwords dynamically.
- The ability to define such rules is beneficial when you know more information about the password structure of whatever your target is.
 
Common Custom Rules:

- Password complexity is good! However, we can exploit the fact that most users will be predictable in the location of these symbols.
- many users will use something like the following:
    - Polopassword1!
- Consider the password with a capital letter first and a number followed by a symbol at the end.
- This familiar pattern of the password, appended and prepended by modifiers (such as capital letters or symbols), is a memorable pattern that people use and reuse when creating passwords.
- This pattern can let us exploit password complexity predictability.
- Now, this does meet the password complexity requirements; however, as attackers, we can exploit the fact that we know the likely position of these added elements to create dynamic passwords from our wordlists.
 
How to create Custom Rules:

- Custom rules are defined in the john.conf file.
- It is usually located in /etc/john/john.conf
- The first line:
    - [List.Rules:THMRules] is used to define the name of your rule; this is what you will use to call your custom rule a John argument.
- We then use a regex style pattern match to define where the word will be modified;
- we will only cover the primary and most common modifiers here:
    - Az: Takes the word and appends it with the characters you define
    - A0: Takes the word and prepends it with the characters you define
    - c: Capitalises the character positionally
- These can be used in combination to define where and what in the word you want to modify.
- Lastly, we must define what characters should be appended, prepended or otherwise included.
- We do this by adding character sets in square brackets [ ] where they should be used.
- These follow the modifier patterns inside double quotes " ".
- Here are some common examples:
    - [0-9]: Will include numbers 0-9
    - [0]: Will include only the number 0
    - [A-z]: Will include both upper and lowercase
    - [A-Z]: Will include only uppercase letters
    - [a-z]: Will include only lowercase letters
- Please note that:
    - [a]: Will include only a
    - [!£$%@]: Will include the symbols !, £, $, %, and @
 
- Putting this all together, to generate a wordlist from the rules that would match the example password Polopassword1! (assuming the word polopassword was in our wordlist),
- we would create a rule entry that looks like this:
    - [List.Rules:PoloPassword]
    - cAz"[0-9] [!£$%@]"
- Utilises the following:
- c: Capitalises the first letter
- Az: Appends to the end of the word
- [0-9]: A number in the range 0-9
- [!£$%@]: The password is followed by one of these symbols
 
Using Custom Rules:

- We could then call this custom rule a John argument using the  --rule=PoloPassword flag.

As a full command: john --wordlist=[path to wordlist] --rule=PoloPassword [path to file]
 
- Jumbo John already has an extensive list of custom rules containing modifiers for use in almost all cases.
- If you get stuck, try looking at those rules [around line 678] if your syntax isn’t working correctly.
      

Cracking Password Protected Zip Files:  
Zip2John:

- Similarly to the unshadow tool we used previously, we will use the zip2john tool to convert the Zip file into a hash format that John can understand 
- The primary usage is like this:
    - [options]: Allows you to pass specific checksum options to zip2john; this shouldn’t often be necessary
    - [zip file]: The path to the Zip file you wish to get the hash of
    - \>: This redirects the output from this command to another file
    - [output file]: This is the file that will store the output
- Example: zip2john zipfile.zip \> zip_hash.txt

zip2john [options] [zip file] \> [output file]
 
Cracking:

- We’re then able to take the file we output from zip2john in our example use case, zip_hash.txt, and, as we did with unshadow, feed it directly into John as we have made the input specifically for it.

john --wordlist=/usr/share/wordlists/rockyou.txt zip_hash.txt
          

Cracking Password-Protected RAR Archives:  
Cracking a Password-Protected RAR Archive:

- We can use a similar process to the one we used in the last task to obtain the password for RAR archives.
 
Rar2John:

- Almost identical to the zip2john tool, we will use the rar2john tool to convert the RAR file into a hash format that John can understand.
- The basic syntax is as follows:
    - rar2john: Invokes the rar2john tool
    - [rar file]: The path to the RAR file you wish to get the hash of
    - \>: This redirects the output of this command to another file
    - [output file]: This is the file that will store the output from the command
- Example: /opt/john/rar2john rarfile.rar \> rar_hash.txt

rar2john [rar file] \> [output file]
 
Cracking:

- we can take the file we output from rar2john in our example use case, rar_hash.txt, and feed it directly into John as we did with zip2john.

john --wordlist=/usr/share/wordlists/rockyou.txt rar_hash.txt
 - What are the contents of the flag inside the zip file? hintL: install an utility called unrar
       
Cracking SSH Keys with John:  
Cracking SSH Key Passwords:

- Let’s explore one more use of John that comes up semi-frequently in CTF challenges—using John to crack the SSH private key password of id_rsa files.
- Unless configured otherwise, you authenticate your SSH login using a password.
- However, you can configure key-based authentication, which lets you use your private key, id_rsa, as an authentication key to log in to a remote machine over SSH.
- However, doing so will often require a password to access the private key; here, we will be using John to crack this password to allow authentication over SSH using the key.
 
SSH2John:

- Who could have guessed it, another conversion tool? Well, that’s what working with John is all about.
- As the name suggests, ssh2john converts the id_rsa private key, which is used to log in to the SSH session, into a hash format that John can work with.
- Jokes aside, it’s another beautiful example of John’s versatility.
- The syntax is about what you’d expect.
    - ssh2john: Invokes the ssh2john tool
    - [id_rsa private key file]: The path to the id_rsa file you wish to get the hash of
    - \>: This is the output director. We’re using it to redirect the output from this command to another file.
    - [output file]: This is the file that will store the output from
- Example: /opt/john/ssh2john.py id_rsa \> id_rsa_hash.txt

ssh2john [id_rsa private key file] \> [output file]
 
Cracking:

- For the final time, we’re feeding the file we output from ssh2john, which in our example use case is called id_rsa_hash.txt and, as we did with rar2john, we can use this seamlessly with John:

john --wordlist=/usr/share/wordlists/rockyou.txt id_rsa_hash.txt
        
Further Reading:

- Thank you for completing this room on John the Ripper! I hope you’ve learnt a lot along the way.
- I’m sure you understand the basic principles and pattern of using John with even the most obscure supported hashes by now.
- I’d recommend checking out the Openwall Wiki [here](https://www.openwall.com/john/) for more information about using John and advice, updates, or news about the tool.

---
_@kayShahbaaz_