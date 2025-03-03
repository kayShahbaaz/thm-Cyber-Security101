# TLS, SSH, VPN (Networking Secure Protocols)

TLS:

- Like SSL, its predecessor, TLS is a cryptographic protocol operating at the OSI model’s transport layer. 
- Generally getting a certificate signed requires paying an annual fee. However, [Let’s Encrypt](https://letsencrypt.org/) allows you to get your certificate signed for free.
- Which type of certificates should not be used to confirm the authenticity of a server? "self-signed certificate"
 
HTTP Over TLS:

- HTTPS, is basically HTTP over TLS.
- The screenshot below gives a clear idea of how an adversary can easily read all the traffic exchanged between the client and the server.
- ![alt text](images/image-14.png)
- As shown below, The exchanged traffic is encrypted; the red is sent by the client, and the blue is sent by the server. There is no way to know the contents without acquiring the encryption key.
- ![alt text](images/image-15.png)
- The key takeaway is that TLS offered security for HTTP without requiring any changes in the lower or higher layer protocols.
- In other words, TCP and IP were not modified, while HTTP was sent over TLS the way it would be sent over TCP.
 
SMTPS, POP3S, and IMAPS:

- Similar after adding to TLS, how HTTP gets an appended S for _Secure_ and becomes HTTPS, SMTP, POP3, and IMAP become SMTPS, POP3S, and IMAPS, respectively.
- Using these protocols over TLS is no different than using HTTP over TLS; therefore, almost all the points from the HTTPS discussion apply to these protocols.
- The insecure versions use the default TCP port numbers shown in the table below:
- ![alt text](images/image-16.png)
- The secure versions, i.e., over TLS, use the following TCP port numbers by default:
- ![alt text](images/image-17.png)
- TLS can be added to many other protocols; the reasoning and advantages would be similar.
    
SSH:

- It is easy for anyone monitoring the network traffic to get hold of your login credentials once you use telnet
- To secure this, SSH introduced
- Nowadays, when you use an SSH client, it is most likely based on OpenSSH libraries and source code.
- While the TELNET server listens on port 23, the SSH server listens on port 22.
- OpenSSH offers several benefits. We will list a few key points:
    - **Secure authentication**: Besides password-based authentication, SSH supports public key and two-factor authentication.
    - **Confidentiality**: OpenSSH provides end-to-end encryption, protecting against eavesdropping. Furthermore, it notifies you of new server keys to protect against man-in-the-middle attacks.
    - **Integrity**: In addition to protecting the confidentiality of the exchanged data, cryptography also protects the integrity of the traffic.
    - **Tunneling**: SSH can create a secure “tunnel” to route other protocols through SSH. This setup leads to a VPN-like connection.
    - **X11 Forwarding**: If you connect to a Unix-like system with a graphical user interface, SSH allows you to use the graphical application over the network.
- You would issue the command ssh username@hostname to connect to an SSH server.
- If the username is the same as your logged-in username, you only need ssh hostname. Then, you will be asked for a password;
- however, if public-key authentication is used, you will be logged in immediately.
- The screenshot below shows an example of running Wireshark on a remote Kali Linux system. The argument -X is required to support running graphical interfaces, for example, ssh 192.168.124.148 -X. (The local system needs to have a suitable graphical system installed.)
- ![alt text](images/image-18.png)
   

SFTP and FTPS:

- you can connect using a command such as sftp username@hostname.
- Once logged in, you can issue commands such as get filename and put filename to download and upload files, respectively.
- Generally speaking, SFTP commands are Unix-like and can differ from FTP commands.

SFTP vs FTPS:

- SFTP and FTPS are both protocols for securely transferring files over networks. 
- SFTP is based on SSH (Secure Shell) and FTPS is a more secure version of FTP
- SFTP is a packet-based protocol that uses a single connection to encrypt data and commands. 
- FTPS uses two separate channels for data and commands, which can make firewall management more complicated. 
- SFTP is generally considered more secure than FTPS because SSH is considered more robust than SSL/TLS. 
   

VPN:

- Consider a company with offices in different geographical locations. Can this company connect all its offices and sites to the main branch so that any device can access the shared resources as if physically located in the main branch? The answer is yes;
- furthermore, the most economical solution would be setting up a virtual private network (VPN) using the Internet infrastructure. The focus here is on the V for Virtual in VPN.
- When the Internet was designed, the TCP/IP protocol suite focused on delivering packets.
- For example, if a router gets out of service, the routing protocols can adapt and pick a different route to send their packets.
- If a packet was not acknowledged, TCP has built-in mechanisms to detect this situation and resend. However, no mechanisms are in place to ensure that **all data** leaving or entering a computer is protected from disclosure and alteration.
- A popular solution was the setup of a VPN connection. The focus here is on the P for Private in VPN.
- Almost all companies require “private” information exchange in their virtual network. So, a VPN provides a very convenient and relatively inexpensive solution.
- The main requirements are Internet connectivity and a VPN server and client.
- ![alt text](images/image-19.png)
-  a company with two remote branches connecting to the main branch. A VPN client in the remote branches is expected to connect to the VPN server in the main branch. In this case, the VPN client will encrypt the traffic and pass it to the main branch via the established VPN tunnel (shown in blue). The VPN traffic is limited to the blue lines; the green lines would carry the decrypted VPN traffic.
 
- Once a VPN tunnel is established, all our Internet traffic will usually be routed over the VPN connection, i.e. via the VPN tunnel.
- Consequently, when we try to access an Internet service or web application, they will not see our public IP address but the VPN server’s. This is why some Internet users connect over VPN to circumvent geographical restrictions.
- Furthermore, the local ISP will only see encrypted traffic, which limits its ability to censor Internet access.
 
- if a user connects to a VPN server in Japan, they will appear to the servers they access as if located in Japan.
- These servers will customise their experience accordingly, such as redirecting them to the Japanese version of the service. T
- he screenshot below shows the Google Search page after connecting to a VPN server in Japan.
- ![alt text](images/image-20.png)

DNS leak test:

- although in many scenarios, one would establish a VPN connection to route all the traffic over the VPN tunnel, some VPN connections don’t do this.
- The VPN server may be configured to give you access to a private network but not to route your traffic.
- Furthermore, some VPN servers leak your actual IP address, although they are expected to route all your traffic over the VPN.
- Depending on why you are using a VPN connection, you might need to run a few more tests, such as a DNS leak test.
   

Closing Notes

- In this room, we covered three main approaches to secure network traffic.
- The first approach is to use TLS, which provides a convenient way to secure many protocols, such as HTTP, SMTP, and POP3. Protocols secured with TLS usually get an S, for _Secure_, added to their names, such as HTTPS, SMTPS, and POP3S.
- The second approach to secure network traffic is to use SSH. Although SSH is mainly used for remote access, it can also transfer files securely and establish secure tunnels. Creating an SSH tunnel is a solid choice if you want to pass the traffic of a plaintext protocol, such as VNC.
- The last approach we covered to secure network traffic is using VPN connections.
- A VPN connection is usually the perfect option for conne cting two company branches.
   
![alt text](images/image-21.png)

---
_@kayShahbaaz_