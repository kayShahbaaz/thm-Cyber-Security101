# OSI, TCP-IP (Networking Concepts)

- thmPreSec/ Network Fundamentals/ OSI Model
 
**TCP/IP:**

- developed in the 1970s by the Department of Defense (DoD)
- why DoD would create such a model. One of the strengths of this model is that it allows a network to continue to function as parts of it are out of service, for instance, due to a military attack
- This capability is possible in part due to the design of the routing protocols to adapt as the network topology changes.
- In the ISO OSI model, we went from bottom to top. But in this from top to bottom
- ![alt text](images/image.png)
- Many modern networking textbooks show the TCP/IP model as five layers instead of four. (They also include Physical layer)
   

**IP Addresses and Subnets:**

- Every host on the network needs a unique identifier for other hosts to communicate with him.
- we need to assign an IP address for each device connected to the network.
- At the risk of oversimplifying things, the 0 and 255 are reserved for the network and broadcast addresses, respectively.
- In other words, 192.168.1.0 is the network address, while 192.168.1.255 is the broadcast address
- ![alt text](images/image-1.png)
- ![alt text](images/image-2.png)

**Private Addresses:**

- RFC 1918 defines the following three ranges of private IP addresses:
    - 10.0.0.0 - 10.255.255.255 (10/8)
    - 172.16.0.0 - 172.31.255.255 (172.16/12)
    - 192.168.0.0 - 192.168.255.255 (192.168/16)
- A private IP address cannot reach or be reached from the outside world.
- For a private IP address to access the Internet, the router must have a public IP address and must support Network Address Translation (NAT)
   

**UDP and TCP:**

- UDP:
    -  UDP does not even provide a mechanism to know that the packet has been delivered.
    - we need a mechanism to determine the sending and receiving process. This can be achieved by using port numbers.
    - A port number uses two octets; consequently, it ranges between 1 and 65535; port 0 is reserved.
    - (The number 65535 is calculated by the expression 216 − 1.)
- TCP:
    - A TCP connection is established using what’s called a three-way handshake. Syn, syn-ack, ack
    - Similar to UDP, TCP identifies the process of initiating or waiting (listening) for a connection using port numbers.
    - As stated, a valid port number ranges between 1 and 65535 because it uses two octets and port 0 is reserved.
   

**Encapsulation:**

- ![alt text](images/image-3.png)
 
The Life of a Packet:
 
- the UDP data unit that encapsulates the application data? Datagram
- the data unit that encapsulates the application data sent over TCP? Segment
   

**Telnet:**

- The TELNET (Teletype Network) protocol is a network protocol for remote terminal connection.
- In simpler words, telnet, a TELNET client, allows you to connect to and communicate with a remote system and issue text commands.
- Although initially it was used for remote administration, we can use telnet to connect to any server listening on a TCP port number.
- On the target virtual machine, different services are running. We will experiment with three of them:
    - Echo server: This server echoes everything you send it. By default, it listens on port 7.
    - Daytime server: This server listens on port 13 by default and replies with the current day and time.
    - Web (HTTP) server: This server listens on TCP port 80 by default and serves web pages.
- we should mention that the echo and daytime servers are considered security risks and should not be run
- To close the connection, press the CTRL + ] keys simultaneously.
- ![alt text](images/image-4.png)
- ![alt text](images/image-5.png)
- ![alt text](images/image-6.png)

- After connecting to port 80, you need to issue the command GET / HTTP/1.1 and identify the host where anything goes, such as Host: telnet.thm.
- Next, you need to press Enter twice so your last input line is a blank line.

---
_@kayShahbaaz_