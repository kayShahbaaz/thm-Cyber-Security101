# Hashing Basics

- Consider the scenario where you just downloaded a 6 GB file and want to know whether the copy you downloaded is identical to the original file, bit for bit. How would you do that?
- you will learn about:
    - Hash functions and collisions
    - The role of hashing in authentication systems
    - Recognizing stored hash values
    - Cracking hash values
    - The use of hashing for integrity protection
    
Hash Functions:

- Hash functions are different from encryption. There is no key, and it’s meant to be impossible (or computationally impractical) to go from the output back to the input.
- A hash function takes some input data of any size and creates a summary or **digest** of that data. The output has a fixed size.
- Any slight change in the input data, even a single bit, should cause a significant change in the output.
- In the terminal below, we can see two files; the first contains the letter T, while the second contains the letter U. If you check T and U in an ASCII table or using hexdump, you will notice that the two letters differ by a single bit.
    - The letter T is 54 in hexadecimal, i.e., 01010100 in binary.
    - The letter U is 55 in hexadecimal, i.e., 01010101 in binary.
- Consequently, the following two files differ by a single bit. However, if we compare their MD5 (Message-Digest Algorithm 5) hashes, their SHA1 (Secure Hash Algorithm 1) hashes, or their SHA-256 (Secure Hash Algorithm 256) hashes, we will notice that they are entirely different. 
- ![alt text](images/image-8.png)
- The output of a hash function is typically raw bytes, which are then encoded.
- Common encodings are base64 or hexadecimal. md5sum, sha1sum, sha256sum, and sha512sum produce their outputs in hexadecimal format.
- Remember that hexadecimal format prints each raw byte as two hexadecimal digits.
 
Why is Hashing Important?:

- Hashing plays a vital role in our daily use of the Internet. Like other cryptographic functions, hashing remains hidden from the user.
- Hashing helps protect data’s integrity and ensure password confidentiality.
 
What’s a Hash Collision?:

- A hash collision is when two different inputs give the same output
- Furthermore, hash functions are designed to prevent an attacker from being able to create, i.e., engineer, a collision intentionally.
- However, because the number of inputs is practically unlimited and the number of possible outputs is limited, this leads to a pigeonhole effect.
    - The **pigeonhole effect** states that the number of items (_pigeons_) is more than the number of containers (_pigeonholes_); some containers must hold more than one item.
    - In other words, in this context, there are a fixed number of different output values for the hash function, but you can give it any size input.
    - As there are more inputs than outputs, some inputs must inevitably give the same output.
    - If you have 21 pigeons and 16 pigeonholes, some of the pigeons are going to share the pigeonholes.
- As a numeric example, if a hash function produces a 4-bit hash value, we only have 16 different hash values.
- The total number of possible hash values is 2_number___of___bits_ = 24 = 16. The probability of a collision is relatively very high.
- MD5 and SHA1 have been attacked and are now considered insecure due to the ability to engineer hash collisions.
- Due to these, you shouldn’t trust either algorithm for hashing passwords or data.
      

Insecure Password Storage for Authentication:

- Hashing has many uses in Cyber Security. In this room, we will focus on two uses:
    - password storage
    - and data integrity.
 
Stories of Insecure Password Storage for Authentication:

- **three insecure practices** when it comes to passwords:
    - Storing passwords in plaintext
    - Storing passwords using a deprecated encryption
    - Storing passwords using an insecure hashing algorithm
      
    
 
**Storing Passwords in Plaintext:**

- **Quite a few data breaches have leaked plaintext passwords.**
- **You’re probably familiar with the “rockyou.txt” password list on Kali** **Linux****, among many other offensive security distributions.**
    - **This password list came from RockYou, a company that developed social media applications and widgets.**
    - **They stored their passwords in plaintext, and the company had a data breach. The text file contains over 14 million passwords.**
    - **You can find rockyou.txt in the /usr/share/wordlists directory.**
    - ![alt text](images/image-9.png) 
**Using an Insecure Encryption Algorithm:**

- **Adobe’s notable data breach was slightly different**
- **password hints were stored in plain text, sometimes containing the password itself.**
 
**Using an Insecure Hash Function:**

- **LinkedIn also suffered a data breach in 2012. LinkedIn used an insecure hashing algorithm, the SHA-1, to store user passwords.**
- **Furthermore, no password salting was used.**
    -  **Password salting refers to adding a salt, i.e., a random value, to the password before it is hashed.**
      

**Using Hashing for Secure Password Storage:**

- What if, instead of storing the password, you just stored its hash value using a secure hashing function?
- This process means you never have to store the user’s password, and if your database is leaked, an attacker will have to crack each password to find out what the password was.
- There’s just one problem with this. What if two users have the same password? As a hash function will always turn the same input into the same output, you will store the same password hash for each user.
- That means if someone cracks that hash, they gain access to more than one account.
- It also means someone can create a Rainbow Table to break the hashes.
    - A **Rainbow Table** is a lookup table of hashes to plaintexts, so you can quickly find out what password a user had just from the hash.
    - A rainbow table trades the time to crack a hash for hard disk space, but it takes time to create.
    - Websites like [CrackStation](https://crackstation.net/) and [Hashes.com](https://hashes.com/en/decrypt/hash) internally use massive rainbow tables to provide fast password cracking for **hashes without salts**.
    - Doing a lookup in a sorted list of hashes is quicker than trying to crack the hash.
 
Protecting Against Rainbow Tables:

- To protect against rainbow tables, we add a salt to the passwords.
- The salt is added to either the start or the end of the password before it’s hashed, and this means that every user will have a different password hash even if they have the same password.
- Hash functions like Bcrypt and Scrypt handle this automatically.
- Salts don’t need to be kept private.
- Consider this example following good security practices when storing user passwords:
    1. We select a secure hashing function, such as Argon2, Scrypt, Bcrypt, or PBKDF2.
    2. We add a unique salt to the password, such as Y4UV*^(=go_!
    3. Concatenate the password with the unique salt. For example, if the password is AL4RMc10k, the result string would be AL4RMc10kY4UV*^(=go_!
    4. Calculate the hash value of the combined password and salt. In this example, using the chosen algorithm, you need to calculate the hash value of AL4RMc10kY4UV*^(=go_!.
    5. Store the hash value and the unique salt used (Y4UV*^(=go_!).
 
Using Encryption to Store Passwords:

- Considering the problem of saving passwords for authentication, why don’t we encrypt passwords instead of all these cumbersome steps
- The reason is that even if we select a secure hashing algorithm to encrypt the passwords before storing them, we still need to store the used key.
- Consequently, if someone gets the key, they can easily decrypt all the passwords.
      

Recognising Password Hashes:

- From the cyber defensive security perspective, we covered how to store passwords securely for authentication systems.
- Let’s tackle this from the offensive security perspective; if we start with a hash, how can we recognise its type, eventually crack it, and recover the original password?
    - Automated hash recognition tools such as [hashID](https://pypi.org/project/hashID/) exist but are unreliable for many formats.
    - For hashes that have a prefix, the tools are reliable. Use a healthy combination of context and tools. 
    -  If you find the hash in a web application database, it’s more likely to be MD5 than NTLM (NT LAN Manager).
    - Automated hash recognition tools often get these hash types mixed up, highlighting the importance of learning yourself.  
Linux Passwords:

- On Linux, password hashes are stored in /etc/shadow, which is normally only readable by root.
- They used to be stored in /etc/passwd, which was readable by everyone.
- The shadow file contains the password information.
- Each line contains nine fields, separated by colons (:). The first two fields are the login name and the encrypted password.
- More information about the other fields can be found by executing man 5 shadow on a Linux system.
- The encrypted password field contains the hashed passphrase with four components:
    - prefix (algorithm id),
    - options (parameters),
    - salt,
    - and hash.
- It is saved in the format $prefix$options$salt$hash.
- The prefix makes it easy to recognise Unix and Linux-style passwords; it specifies the hashing algorithm used to generate the hash.
- Here’s a quick table of some of the most common Unix-style password prefixes you might encounter. 
- ![alt text](images/image-10.png)
 
Modern Linux Example:

- Consider the following line from a modern Linux system’s shadow password file.
- ![alt text](images/image-11.png)
- In the example above, we have four parts separated by $:
    - y indicates the hash algorithm used, **yescrypt**
    - j9T is a parameter passed to the algorithm
    - 76UzfgEM5PnymhQ7TlJey1 is the salt used
    - /OOSg64dhfF.TigVPdzqiFang6uZA4QA1pzzegKdVm4 is the hash value
 
MS Windows Passwords:

- MS Windows passwords are hashed using NTLM, a variant of MD4.
- They’re visually identical to MD4 and MD5 hashes.
- On MS Windows, password hashes are stored in the SAM (Security Accounts Manager).
       
Password Cracking:

- We’ve already mentioned rainbow tables as a method to crack hashes that don’t use a salt, but what if there’s a salt involved?
- You can’t “decrypt” password hashes. They’re not encrypted.
- You have to crack the hashes by hashing many different inputs (such as rockyou.txt as it covers many possible passwords), potentially adding the salt if there is one and comparing it to the target hash. Once it matches, you know what the password was.
- Tools like [Hashcat](https://hashcat.net/hashcat/) and [John the Ripper](https://www.openwall.com/john/) are commonly used for these purposes.
 
Cracking Passwords with GPUs:

- Modern GPUs (Graphics Processing Units) have thousands of cores. They are specialised in digital image processing and accelerating computer graphics.
- Although they can’t do the same sort of work that a CPU can, they are very good at some mathematical calculations involved in hash functions.
- You can use a graphics card to crack many hash types quickly.
- Some hashing algorithms, such as Bcrypt, are designed so that hashing on a GPU does not provide any speed improvement over using a CPU; this helps them resist cracking.
 
Cracking on VMs?":

- It’s worth mentioning that VMs (Virtual Machines) normally don’t have access to the host’s graphics card(s).
- If you want to run [Hashcat](https://hashcat.net/hashcat/), it’s best to run it on your host to make the most of your GPU, if available.
- If you prefer MS Windows, you are in luck; MS Windows builds are available on the website, and you can run it from PowerShell. 
- [John the Ripper](https://www.openwall.com/john/) uses CPU by default and works in a VM out of the box, although you may get better speeds running it on the host OS to avoid any virtualisation overhead and make the most of your CPU cores and threads.
 
Time to Crack Some Hashes:

- Hashcat uses the following basic syntax: hashcat -m \<hash_type\> -a \<attack_mode\> hashfile wordlist, where:
    - -m \<hash_type\> specifies the hash-type in numeric format. For example, -m 1000 is for NTLM. Check the official documentation (man hashcat) and [example page](https://hashcat.net/wiki/doku.php?id=example_hashes) to find the hash type code to use.
    - -a \<attack_mode\> specifies the attack-mode. For example, -a 0 is for straight, i.e., trying one password from the wordlist after the other.
    - hashfile is the file containing the hash you want to crack.
    - wordlist is the security word list you want to use in your attack.
- For example, hashcat -m 3200 -a 0 hash.txt /usr/share/wordlists/rockyou.txt will treat the hash as Bcrypt and try the passwords in the rockyou.txt file.
          
Hashing for Integrity Checking:

- In Task 3, we mentioned that we would focus on two uses of hashing: password storage and data integrity.
- We have extensively discussed how hashing secures passwords in authentication systems.
- In this task, we will discuss how we can use hash functions to check the integrity of files.
- The text file listed below shows the SHA256 hash of two Fedora Workstation ISO files.
- If running sha256sum on the file you downloaded returned the same hash listed in this signed file, you can be confident that your file is identical to the official one.
- ![alt text](images/image-12.png)
- You can also use hashing to find duplicate files; if two documents have the same hash, they are the same document. This is very convenient for finding and deleting duplicate files.  
HMACs:

- **HMAC (Keyed-Hash Message Authentication Code)** is a type of message authentication code (MAC) that uses a cryptographic hash function in combination with a secret key to verify the authenticity and integrity of data.
- The following steps give you a fair idea of how HMAC works.
    1. The secret key is padded to the block size of the hash function.
    2. The padded key is XORed with a constant (usually a block of zeros or ones).
    3. The message is hashed using the hash function with the XORed key.
    4. The result from Step 3 is then hashed again with the same hash function but using the padded key XORed with another constant.
    5. The final output is the HMAC value, typically a fixed-size string.
![alt text](images/image-13.png)
- Technically speaking, the HMAC function is calculated using the following expression:

_HMAC_(_K_,_M_) = _H_((_K_⊕_opad_)||_H_((_K_⊕_ipad_)||_M_))

- M and K represent the message and the key
    
Conclusion:

- Before moving on, we should distinguish between **hashing**, **encoding**, and **encryption**.
- **Hashing**, as already stated, is a process that takes input data and produces a hash value, a fixed-size string of characters, also referred to as digest.
    - This hash value uniquely represents the data, and any change in the data, no matter how small, should lead to a change in the hash value.
    - Hashing should not be confused with encryption or encoding; hashing is one-way, and you can’t reverse the process to get the original data.
- **Encoding** converts data from one form to another to make it compatible with a specific system.
    - ASCII, UTF-8, UTF-16, UTF-32, ISO-8859-1, and Windows-1252 are valid encoding methods for the English language.
    - Note that UTF-8, UTF-16, and UTF-32 are Unicode encodings, and they can represent characters from other languages, such as Arabic and Japanese.
    - Another type of encoding commonly used when sending or saving data is not for any specific language. Examples include Base32 and Base64 encoding
    - following example of using base64 to encode and decode.
    ![alt text](images/image-14.png)
    - Encoding should not be confused with encryption, as using a specific encoding does not protect the confidentiality of the message.
    - Encoding is reversible; anyone can change the data encoding with the right tools.
- Only **encryption**, which we covered in the previous rooms, protects data confidentiality using a cryptographic cipher and a key.
    - Encryption is reversible, provided we know the cipher and can access the key.
 
- To continue with this module, join [John the Ripper](https://tryhackme.com/r/room/johntheripperbasics);
- however, if you would like to gain more in-depth information about cryptography, consider this [room](https://tryhackme.com/r/room/cryptographyintro) that dives into more concepts and showcases more tools related to cryptography.

---
_@kayShahbaaz_