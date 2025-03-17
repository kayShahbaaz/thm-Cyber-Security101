# Public Key Cryptography Basics (RSA, Diffie-Hellman, SSH, SSL-TLS Certificates,       PGP and GPG)

- CIA Triad:
    - **Authentication**: You want to be sure you communicate with the right person, not someone else pretending.
    - **Authenticity**: You can verify that the information comes from the claimed source.
    - **Integrity**: You must ensure that no one changes the data you exchange.
    - **Confidentiality**: You want to prevent an unauthorised party from eavesdropping on your conversations.
   

Common Use of Asymmetric Encryption:

- Asymmetric encryption is relatively slow compared to symmetric encryption; therefore, we rely on asymmetric encryption to negotiate and agree on symmetric encryption ciphers and keys.
- you could ask your friend for a lock. Only your friend has the key for this lock, and we’ll assume you have an indestructible box you can lock with it.
- If you send the instructions in a locked box to your friend, they can unlock it once it reaches them and read the instructions.
- After that, you can communicate using the secret code without the risk of people snooping.
- ![alt text](images/image-1.png)
- Consequently, you would only need to use asymmetric cryptography once so that it won’t affect the speed, and then you can communicate privately using symmetric encryption.
- In reality, you need more cryptography to verify that the person you’re talking to is who they say they are. This is achieved using digital signatures and certificates
      

RSA:

- RSA is a public-key encryption algorithm that enables secure data transmission over insecure channels
 
The Math That Makes RSA Secure:

- RSA is based on the mathematically difficult problem of factoring a large number.
- Multiplying two large prime numbers is a straightforward operation; however, finding the factors of a huge number takes much more computing power.
- It cannot factorise a number with more than 600 digits. And you would agree that the multiplication of the two huge prime numbers, each around 300 digits, would be easier than the factorisation of their product.
- In the following simplified numerical example, we see the RSA algorithm in action:
    1. Bob chooses two prime numbers: _p_ = 157 and _q_ = 199. He calculates _n_ = _p_ × _q_ = 31243.
    2. With _ϕ_(_n_) = _n_ − _p_ − _q_ + 1 = 31243 − 157 − 199 + 1 = 30888, Bob selects _e_ = 163 such that _e_ is relatively prime to _ϕ_(_n_); moreover, he selects _d_ = 379, where _e_ × _d_ = 1 mod _ϕ_(_n_), i.e., _e_ × _d_ = 163 × 379 = 61777 and 61777 mod 30888 = 1. The public key is (_n_,_e_), i.e., (31243,163) and the private key is $(n,d), i.e., (31243,379).
    3. φ(n)=(p−1)×(q−1)
    4. Let’s say that the value they want to encrypt is _x_ = 13, then Alice would calculate and send _y_ = _x__e_ mod _n_ = 13163 mod 31243 = 16341.
    5. Bob will decrypt the received value by calculating _x_ = _y__d_ mod _n_ = 16341379 mod 31243 = 13. This way, Bob recovers the value that Alice sent.
- It is worth repeating that in this example, we picked a three-digit prime number, while in an actual application, _p_ and _q_ would be at least a 300-digit prime number each.
   

RSA in CTFs:

- The math behind RSA comes up relatively often in CTFs, requiring you to calculate variables or break some encryption based on them
- One good example of an RSA CTF challenge is the [Breaking RSA](https://tryhackme.com/r/room/breakrsa) room.
- There are some excellent tools for defeating RSA challenges in CTFs. My favourite is [RsaCtfTool](https://github.com/Ganapati/RsaCtfTool), which has worked well for me. I’ve also had some success with [rsatool](https://github.com/ius/rsatool).
- You need to know the main variables for RSA in CTFs: p, q, m, n, e, d, and c. As per our numerical example:
    - p and q are large prime numbers
    - n is the product of p and q
    - The public key is n and e
    - The private key is n and d
    - m is used to represent the original message, i.e., plaintext
    - c represents the encrypted text, i.e., ciphertext
- Crypto CTF challenges often present you with a set of these values, and you need to break the encryption and decrypt a message to retrieve the flag.
       
Diffie-Hellman Key Exchange:

- **Key exchange** aims to establish a shared secret between two parties.
- It is a method that allows two parties to establish a shared secret over an insecure communication channel without requiring a pre-existing shared secret and without an observer being able to get this key.
- Consequently, this shared key can be used for symmetric encryption in subsequent communications.
- Alice and Bob want to talk securely. They want to establish a shared key for symmetric cryptography but don’t want to use asymmetric cryptography for the key exchange. This is where the Diffie-Hellman Key Exchange comes in.
    1. Alice and Bob agree on the **public variables**: a large prime number _p_ and a generator _g_, where 0 \< _g_ \< _p_. These values will be disclosed publicly over the communication channel. Although insecurely small, we will choose _p_ = 29 and _g_ = 3 to simplify our calculations.
    2. Each party chooses a private integer. As a numerical example, Alice chooses _a_ = 13, and Bob chooses _b_ = 15. Each of these values represents a **private key** and must not be disclosed.
    3. It is time for each party to calculate their **public key** using their private key from step 2 and the agreed-upon public variables from step 1. Alice calculates _A_ = _g__a_ mod _p_ = 313 mod 29 = 19 and Bob calculates _B_ = _g__b_ mod _p_ = 315 mod 29 = 26. These are the public keys.
    4. Alice and Bob send the keys to each other. Bob receives _A_ = _g__a_ mod _p_ = 19, i.e., Alice’s public key. And Alice receives _B_ = _g__b_ mod _p_ = 26, i.e., Bob’s public key. This step is called the **key exchange**.
    5. Alice and Bob can finally calculate the **shared secret** using the received public key and their own private key. Alice calculates _B__a_ mod _p_ = 2613 mod 29 = 10 and Bob calculates _A__b_ mod _p_ = 1915 mod 29 = 10. Both calculations yield the same result, _g__ab_ mod _p_ = 10, the shared secret key.
![alt text](images/image-2.png)  
- Diffie-Hellman Key Exchange is often used alongside RSA public key cryptography. Diffie-Hellman is used for key agreement, while RSA is used for digital signatures, key transport, and authentication, among many others.
- For instance, RSA helps prove the identity of the person you’re talking to via digital signing, as you can confirm based on their public key. This would prevent someone from attacking the connection with a man-in-the-middle attack against Alice by pretending to be Bob. 
       
SSH:  
Authenticating the Server:

- ![alt text](images/image-3.png)
- In the above interaction, the SSH client confirms whether we recognise the server’s public key fingerprint.
- ED25519 is the public-key algorithm used for digital signature generation and verification in this example.
- Our SSH client didn’t recognise this key and is asking us to confirm whether we want to continue with the connection.
- This warning is because a man-in-the-middle attack is probable; a malicious server might have intercepted the connection and replied, pretending to be the target server.
- In this case, the user must authenticate the server, i.e., confirm the server’s identity by checking the public key signature. Once you answer with “yes”, the SSH client will record this public key signature for this host.
- In the future, it will connect you silently unless this host replies with a different public key.
 
Authenticating the Client:

- Now that we have confirmed that we are talking with the correct server, we need to identify ourselves and get authenticated.
- In many cases, SSH users are authenticated using usernames and passwords
- However, considering the inherent issues with passwords, this does not fall within the best security practices.
-  SSH configured with key authentication uses public and private keys to prove the client is a valid and authorised user on the server. 
- By default, SSH keys are RSA keys.
- You can choose which algorithm to generate and add a passphrase to encrypt the SSH key.
- ssh-keygen is the program usually used to generate key pairs. It supports various algorithms, as shown on its manual page below.
- ![alt text](images/image-4.png)
 
- Let’s generate a key pair with the default options.
- ![alt text](images/image-5.png)
- In the above example, we didn’t use a passphrase
- Let’s look at the generated public key, id_ed25519.pub, and the generated private key, id_ed25519.
- ![alt text](images/image-6.png)
- Note that the private key is shared above for demonstration purposes and was purged afterwards.
- Sharing a private key would be the most insecure act anyone can commit against their security.
- On another note, had we used -t rsa, the resulting keys would have been much longer.
   

SSH Private Keys, Passphrase

-  you should treat your private SSH keys like passwords.
- Someone with your private key can log in to servers that accept it, i.e., include it among the authorised keys, unless the key is encrypted with a passphrase.
- It’s very important to mention that the passphrase used to decrypt the private key doesn’t identify you to the server at all; it only decrypts the SSH private key.
- The passphrase is never transmitted and never leaves your system.
- Using tools like John the Ripper, you can attack an encrypted SSH key to attempt to find the passphrase,
   

Good Practices:

- When generating an SSH key to log in to a remote machine, you should generate the keys on your machine and then copy the public key over, as this means the private key never exists on the target machine using ssh-copy-id.
- However, this doesn’t matter as much for temporary keys generated to access CTF boxes.
- The permissions must be set up correctly to use a private SSH key; otherwise, your SSH client will ignore the file with a warning.
- Only the owner should be able to read or write to the private key (600 or stricter). 
- ssh -i privateKeyFileName user@host is how you specify a key for the standard Linux OpenSSH client.
 
**Keys Trusted by the Remote Host:**

- **The ~/.ssh folder is the default place to store these keys for OpenSSH.**
- **The authorized_keys (note the US English spelling) file in this directory holds public keys that are allowed access to the server if key authentication is enabled.**
- **By default on many** **Linux** **distributions, key authentication is enabled as it is more secure than using a password to authenticate.**
- **Only key authentication should be accepted if you want to allow** **SSH** **access for the root user.**
 
Using SSH Keys to Get a “Better Shell”:

- During CTFs, penetration testing, and red teaming exercises, SSH keys are an excellent way to “upgrade” a reverse shell, assuming the user has login enabled.
- Note that www-data usually does not allow this, but regular users and root will work.
- Leaving an SSH key in the authorized_keys file on a machine can be a useful backdoor, and you don’t need to deal with any of the issues of unstabilised reverse shells like Control-C or lack of tab completion.
      

Digital Signatures and Certificates:  
What’s a Digital Signature?:

- Digital signatures provide a way to verify the authenticity and integrity of a digital message or document.
- Proving the authenticity of files means we know who created or modified them.
- Using asymmetric cryptography, you produce a signature with your private key, which can be verified using your public key. Only you should have access to your private key, which proves you signed the file.
- In many modern countries, digital and physical signatures have the same legal value.
- The simplest form of digital signature is encrypting the document with your private key.
- Some articles use terms such as electronic signature and digital signature interchangeably. They refer to pasting an image of a signature on top of a document. This approach does not prove the document’s integrity, as anyone can copy and paste an image.
- In this task, we use the term _digital signature_ to refer to signing a document using a private key or a certificate.
 
Certificates: Prove Who You Are!:

- Certificates are an essential application of public key cryptography, and they are also linked to digital signatures.
- A common place where they’re used is for HTTPS.
- How does your web browser know that the server you’re talking to is the real tryhackme.com?
- The answer lies in certificates. The web server has a certificate that says it is the real tryhackme.com.
- The certificates have a chain of trust, starting with a root CA (Certificate Authority). From install time, your device, operating system, and web browser automatically trust various root CAs. - Let’s say you have a website and want to use HTTPS. This step requires having a TLS certificate. You can get one from the various certificate authorities for an annual fee.
- Furthermore, you can get your own TLS certificates for domains you own using [Let's Encrypt](https://letsencrypt.org/) for free.
- If you run a website, it’s worth setting up and switching to HTTPS, as any modern website would do.
       
PGP and GPG:

- **PGP** stands for Pretty Good Privacy. It’s software that implements encryption for encrypting files, performing digital signing, and more
-  [GnuPG or GPG](https://gnupg.org/) is an open-source implementation of the OpenPGP standard.
- GPG is commonly used in email to protect the confidentiality of the email messages
- Below is an example of generating GPG. 
- ![alt text](images/image-7.png) 
- You may need to use GPG to decrypt files in CTFs.
- With PGP/GPG, private keys can be protected with passphrases in a similar way that we protect SSH private keys.
- If the key is passphrase protected, you can attempt to crack it using John the Ripper and gpg2john.
- The key provided in this task is not protected with a passphrase.
- Due to the importance of the GPG keys, it is vital that you keep a backup copy in a secure location.
- Let’s say you got a new computer. All you need to do is import your key, and you can start decrypting your received messages again:
    - You would use gpg --import backup.key to import your key from backup.key
    - To decrypt your messages, you need to issue gpg --decrypt confidential_message.gpg
      

Conclusion+

- We have defined **cryptography** as the science of securing communication in the presence of adversaries. Other important sciences:
    - **Cryptography** is the science of securing communication and data using codes and ciphers.
    - **Cryptanalysis** is the study of methods to break or bypass cryptographic security systems without knowing the key.
    - **Brute-Force Attack** is an attack method that involves trying every possible key or password to decrypt a message.
    - **Dictionary Attack** is an attack method where the attacker tries dictionary words or combinations of them.
- This room focused on public key cryptography, asymmetric cryptography, and key exchange. It gave you an essential understanding of RSA, Diffie-Hellman, SSH key pairs, digital signatures and certificates, and OpenPGP.
- Now, it is time to learn about hashing.

---
_@kayShahbaaz_