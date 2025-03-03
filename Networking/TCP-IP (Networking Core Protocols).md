# TCP-IP (Networking Core Protocols)

- WHOIS, DNS, HTTP and FTP, SMTP, POP3, and IMAP
   

**DNS: Remembering Addresses:**

- DNS operates at the Application Layer, i.e., Layer 7 of the ISO OSI model
- DNS traffic uses UDP port 53 by default and TCP port 53 as a default fallback
- There are many types of DNS records; however, in this task, we will focus on the following four:
    - A Record
    - AAAA Record
    - CNAME Record
    - MX Record :The MX (Mail Exchange) record
- If you want to look up the IP address of a domain from the command line, you can use a tool such as nslookup
![alt text](images/image-11.png)
- The query above led to four packets.
- In the terminal below, we can see that the first and third packets send DNS queries for the A and AAAA records, respectively. The second and fourth packets show the DNS query responses.
- ![alt text](images/image-12.png)
   

**WHOIS:**

- In the previous task, we covered how a domain name is resolved into an IP address.
- However, for this to happen, someone needs to have the authority to set the A, AAAA, and MX records, among other DNS records for the domain. Whoever registers a domain name is granted this power
- Therefore, if you register example.com, you can set any valid DNS records for example.com.
- You can register any available domain name for one or more years. You need to pay the annual fee
   

**HTTP(S): Accessing the Web:**

- As you remember from [Networking Concepts](https://tryhackme.com/r/room/networkingconcepts), we used the telnet client to connect to the web server running on MACHINE_IP at port 80.
- We had to send a couple of lines: GET / HTTP/1.1 and Host: anything to get the page we wanted. (On some servers, you might get the file without sending Host: anything.) You can use this method to access any page and not just the default page /.
- To get file.html, you would send GET /file.html HTTP/1.1, for instance (GET /file.html might work depending on the web server in use).
- This approach is efficient for troubleshooting as you would be “talking HTTP” with the server.
   

**FTP: Transferring Files:**

- FTP server listens on TCP port 21 by default
- Example commands defined by the FTP protocol are:
    - USER is used to input the username
    - PASS is used to enter the password
    - RETR (retrieve) is used to download a file from the FTP server to the client.
    - STOR (store) is used to upload a file from the client to the FTP server.
   

**SMTP: Sending Email:**

- The SMTP server listens on TCP port 25 by default.
- some of the commands used by your mail client when it transfers an email to an SMTP server:
    - HELO or EHLO initiates an SMTP session
    - MAIL FROM specifies the sender’s email address
    - RCPT TO specifies the recipient’s email address
    - DATA indicates that the client will begin sending the content of the email message.
    - . is sent on a line by itself to indicate the end of the
 
**POP3: Receiving Email:**

- Post Office Protocol version 3 (POP3)
- Connecting to a POP3 server requires authentication
- Some common POP3 commands are:
    - USER \<username\> identifies the user
    - PASS \<password\> provides the user’s password
    - STAT requests the number of messages and total size
    - LIST lists all messages and their sizes
    - RETR \<message_number\> retrieves the specified message
    - DELE \<message_number\> marks a message for deletion
    - QUIT ends the POP3 session applying changes, such as deletions
 
**IMAP: Synchronizing Email:**

- POP3 is enough when working from one device, e.g., your favourite email client on your desktop computer.
- However, what if you want to check your email from your office desktop computer and from your laptop or smartphone?
- IMAP allows synchronizing read, moved, and deleted messages. IMAP is quite convenient when you check your email via multiple clients
- The IMAP protocol commands are more complicated than the POP3 protocol commands. We list a few examples below:
    - LOGIN \<username\> \<password\> authenticates the user
    - SELECT \<mailbox\> selects the mailbox folder to work with
    - FETCH \<mail_number\> \<data_item_name\> Example fetch 3 body[] to fetch message number 3, header and body.
    - MOVE \<sequence_set\> \<mailbox\> moves the specified messages to another mailbox
    - COPY \<sequence_set\> \<data_item_name\> copies the specified messages to another mailbox
    - LOGOUT logs out
-  IMAP server listens on TCP port 143 by default.
   

**Conclusion:**

- In the previous room, we discussed the TELNET protocol; this room focused on other fundamental protocols: DNS, HTTP, FTP, SMTP, POP3, and IMAP.
- With the protocols covered, we now have a better understanding of how domain names are resolved, how web pages are served, and how email is sent and received.
- Another primary purpose of this room is to give you a good understanding of how a protocol functions behind the graphical interfaces.
- The table below summarizes the default port numbers of the protocols we have covered so far.
- ![alt text](images/image-13.png)

---
_@kayShahbaaz_