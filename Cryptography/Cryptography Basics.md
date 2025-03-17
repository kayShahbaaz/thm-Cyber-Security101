# Cryptography Basics

- Cryptography is used to protect confidentiality, integrity, and authenticity.
 
Plaintext to Ciphertext:

- The encryption function is part of the cipher; a cipher is an algorithm to convert a plaintext into a ciphertext and vice versa.
 
Historical Ciphers:

- one of the simplest historical ciphers is the Caesar Cipher from the first century BCE. The idea is simple: shift each letter by a certain number to encrypt the message.
- Consider the following example:
    - Plaintext: TRYHACKME
    - Key: 3 (Assume it is a right shift of 3.)
    - Cipher: Caesar Cipher
- ![alt text](images/image.png)
    
Types of Encryption:

- Symmetric Encryption:
    - **Symmetric encryption**, also known as **symmetric cryptography**, uses the same key to encrypt and decrypt the data.
    - Keeping the key secret is a must; it is also called **private key cryptography**.
    - Furthermore, communicating the key to the intended parties can be challenging as it requires a secure communication channel.
    - Maintaining the secrecy of the key can be a significant challenge, especially if there are many recipients.
    - The problem becomes more severe in the presence of a powerful adversary; consider the threat of industrial espionage, for instance.
    -  DES (Data Encryption Standard), 3DES (Triple DES) and AES (Advanced Encryption Standard).
        - **DES** was adopted as a standard in 1977 and uses a 56-bit key. With the advancement in computing power, in 1999, a DES key was successfully broken in less than 24 hours, motivating the shift to 3DES.
        - **3DES** is DES applied three times; consequently, the key size is 168 bits, though the effective security is 112 bits. 3DES was more of an ad-hoc solution when DES was no longer considered secure. 3DES was deprecated in 2019 and should be replaced by AES; however, it may still be found in some legacy systems.
        - **AES** was adopted as a standard in 2001. Its key size can be 128, 192, or 256 bits.
 
- Asymmetric Encryption:
    - **asymmetric encryption** uses a pair of keys, one to encrypt and the other to decrypt.
    - To protect confidentiality, asymmetric encryption or **asymmetric cryptography** encrypts the data using the public key; hence, it is also called **public key cryptography**.
    - Asymmetric encryption tends to be slower, and many asymmetric encryption ciphers use larger keys than symmetric encryption
    - Example, RSA uses 2048-bit, 3072-bit, and 4096-bit keys; 2048-bit is the recommended minimum key size.
    - Diffie-Hellman also has a recommended minimum key size of 2048 bits but uses 3072-bit and 4096-bit keys for enhanced security.
    - On the other hand, ECC can achieve equivalent security with shorter keys. For example, with a 256-bit key, ECC provides a level of security comparable to a 3072-bit RSA key.
    - Asymmetric encryption is based on a particular group of mathematical problems that are easy to compute in one direction but extremely difficult to reverse. In this context, extremely difficult means practically infeasible.
    - For example, we can rely on a mathematical problem that would take a very long time, for example, millions of years, to solve using today’s technology.
    
Basic Math:

- The building blocks of modern cryptography lie in mathematics. 
- Two mathematical operations that are used in various algorithms:
    - XOR Operation
    - Modulo Operation
-  XOR:
    - XOR compares two bits and returns 1 if the bits are different and 0 if they are the same.
    -  XOR has several interesting properties that make it useful in cryptography and error detection.
    - One key property is that applying XOR to a value with itself results in 0, and applying XOR to any value with 0 leaves it unchanged. This means A ⊕ A = 0, and A ⊕ 0 = A for any binary value A.
    - Additionally, XOR is commutative, i.e., A ⊕ B = B ⊕ A. And it is associative, i.e., (A ⊕ B) ⊕ C = A ⊕ (B ⊕ C).
    - Let’s see how we can make use of the above in cryptography. We will demonstrate how XOR can be used as a basic symmetric encryption algorithm.
        - Consider the binary values P and K, where P is the plaintext, and K is the secret key. The ciphertext is C = P ⊕ K.
        - Now, if we know C and K, we can recover P.
        - We start with C ⊕ K = (P ⊕ K) ⊕ K. But we know that (P ⊕ K) ⊕ K = P ⊕ (K ⊕ K) because XOR is associative.
        - Furthermore, we know that K ⊕ K = 0; consequently, (P ⊕ K) ⊕ K = P ⊕ (K ⊕ K) = P ⊕ 0 = P.
        - In other words, XOR served as a simple symmetric encryption algorithm. In practice, it is more complicated as we need a secret key as long as the plaintext.
- Modulo (% or mod):
    - The modulo operator, _X_%_Y_, is the **remainder**when X is divided by Y.
    - The remainder plays a significant role in cryptography.
    - An important thing to remember about modulo is that it’s not reversible. If we are given the equation _x_%5 = 4, infinite values of _x_ would satisfy this equation.

---
_@kayShahbaaz_