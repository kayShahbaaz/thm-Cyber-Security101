# DHCP, ARP, NAT, ICMP (Networking Essentials)

**DHCP: Give Me My Network Settings:**

- You went to your favourite coffee shop, grabbed your favourite hot drink, and opened your laptop. Your laptop connected to the shop’s WiFi and automatically configured the network, so you could now work on a new TryHackMe room. You didn’t type a single IP address, yet your device is all set up. Let’s see how this happened.
- Whenever we want to access a network, at the very least, we need to configure the following:
    - IP address along with subnet mask
    - Router (or gateway)
    - DNS server
- Whenever we connect our device to a new network, the above configurations must be set according to the new network.
- Manually configuring these settings is a good option, especially for servers.
- Servers are not expected to switch networks; you don’t carry your domain controller and connect it to the coffee shop WiFi.
- Moreover, other devices need to connect to the servers and expect to find them at specific IP addresses.
-  DHCP is an application-level protocol that relies on UDP; the server listens on UDP port 67, and the client sends from UDP port 68.
- Your smartphone and laptop are configured to use DHCP by default.
- DHCP follows four steps: Discover, Offer, Request, and Acknowledge (DORA):
    1. DHCP Discover: The client broadcasts a DHCPDISCOVER message seeking the local DHCP server if one exists.
    2. DHCP Offer: The server responds with a DHCPOFFER message with an IP address available for the client to accept.
    3. DHCP Request: The client responds with a DHCPREQUEST message to indicate that it has accepted the offered IP.
    4. DHCP Acknowledge: The server responds with a DHCPACK message to confirm that the offered IP address is now assigned to this client.
- ![alt text](images/image-7.png)
- the source IP address a client uses when trying to get IP network configuration over DHCP? 0.0.0.0
- the destination IP address that a client uses when it sends a DHCP Discover packet? 255.255.255.255
- At the end of the DHCP process, our device would have received all the configuration needed to access the network or even the Internet. In particular, we expect that the DHCP server has provided us with the following:
    - The leased IP address to access network resources
    - The gateway to route our packets outside the local network
    - A DNS server to resolve domain names (more on this later)
    
**ARP: Bridging Layer 3 Addressing to Layer 2 Addressing:**

- as two hosts communicate over a network, an IP packet is encapsulated within a data link frame as it travels over layer 2.
- Remember that the two common data link layers we use are Ethernet (IEEE 802.3) and WiFi (IEEE 802.11).
- Whenever one host needs to communicate with another host on the same Ethernet or WiFi, it must send the IP packet within a data link layer frame.
- Although it knows the IP address of the target host, it needs to look up the target’s MAC address so the proper data link header can be created.
- the devices on the same Ethernet network do not need to know each other’s MAC addresses all the time; they only need to know each other’s MAC addresses while communicating. Everything revolves around IP addresses. 
- Address Resolution Protocol (ARP) makes it possible to find the MAC address of another device on the Ethernet
- ARP is considered layer 2 because it deals with MAC addresses. Others would argue that it is part of layer 3 because it supports IP operations. What is essential to know is that ARP allows the translation from layer 3 addressing to layer 2 addressing.
    
**ICMP: Troubleshooting Networks:**

- Internet Control Message Protocol (ICMP) is mainly used for network diagnostics and error reporting
- Two popular commands rely on ICMP
    - ping: This command uses ICMP to test connectivity to a target system and measures the round-trip time (RTT).
        - In other words, it can be used to learn that the target is alive and that its reply can reach our system.
    - traceroute: This command is called traceroute on Linux and UNIX-like systems and tracert on MS Windows systems.
        - It uses ICMP to discover the route from your host to the target.

**Ping:**

- The ping command sends an ICMP Echo Request (ICMP Type 8).
- The computer on the receiving end responds with an ICMP Echo Reply (ICMP Type 0).
- In the example below, we used -c 4 to tell the ping command to stop after sending four packets.
- ![alt text](images/image-8.png)
 
**Traceroute:**

- How can we make every router between our system and a target system reveal itself?
- The Internet protocol has a field called Time-to-Live (TTL) that indicates the maximum number of routers a packet can travel through before it is dropped.
- When the TTL reaches zero, the router drops the packet and sends an ICMP Time Exceeded message (ICMP Type 11). (In this context, “time” is measured in the number of routers, not seconds.)
- Some routers don’t respond; in other words, they drop the packet without sending any ICMP messages
- Routers that belong to our ISP might respond, revealing their private IP address.
- Moreover, some routers respond and show their public IP address, and this would let us look up their domain name and discover their geographic location.
- ![alt text](images/image-9.png)      

**Routing:**

- We need a routing algorithm for the router to figure out which link to use.
- we will briefly describe a few routing protocols so that you become familiar with their names:
    - **OSPF (Open Shortest Path First)**: OSPF is a routing protocol that allows routers to share information about the network topology and calculate the most efficient paths for data transmission.
    - EIGRP (Enhanced Interior Gateway Routing Protocol): EIGRP is a Cisco proprietary routing protocol that combines aspects of different routing algorithms.
    - BGP (Border Gateway Protocol): BGP is the primary routing protocol used on the Internet. It allows different networks (like those of Internet Service Providers) to exchange routing information and establish paths for data to travel between these networks.
    - RIP (Routing Information Protocol): RIP is a simple routing protocol often used in small networks. Routers running RIP share information about the networks they can reach and the number of hops (routers) required to get there. As a result, each router builds a routing table based on this information, choosing the routes with the fewest hops to reach each destination.
   

**NAT:**

-  the IPv4 address space would be depleted quickly. One solution to address depletion is Network Address Translation (NAT).
- The idea behind NAT lies in using **one public IP address** to provide Internet access to **many private IP addresses**.
- In other words, if you are connecting a company with twenty computers, you can provide Internet access to all twenty computers by using a single public IP address instead of twenty public IP addresses.
- NAT-supporting routers maintain a table translating network addresses between internal and external networks.
    - Generally, the internal network would use a private IP address range, while the external network would use a public IP address.
- The router maintains a NAT table that maps the internal IP address and port number with its external IP address and port number.
![alt text](images/image-10.png)
- From the laptop perspective, the connection is initiated from its IP address 192.168.0.129 from TCP source port number 15401; however, the web server will see this same connection as being established from 212.3.4.5 and TCP port number 19273, as shown in the translation table. The router does this address translation seamlessly.

---
_@kayShahbaaz_