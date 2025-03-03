# Tcpdump The Basics

- The main challenge when studying networking protocols is that we don’t get a chance to see the protocol “conversations” taking place.
- All the technical complexities are hidden behind friendly and elegant user interfaces
- This room introduces some basic command-line arguments for using Tcpdump.
- The Tcpdump tool and its libpcap library are written in C and C++ 
- The libpcap library is the foundation for various other networking tools today.
- Moreover, it was ported to MS Windows as winpcap.
   

Basic Packet Capture:

- You can run tcpdump without providing any arguments; however, this is only useful to test that you have it installed!
- In any real scenario, we must be specific about what to listen to, where to write, and how to display the packets.
 
Specify the Network Interface: -i INTERFACE

- The first thing to decide is which network interface to listen to using -i INTERFACE.
- You can choose to listen on all available interfaces using -i any;
- alternatively, you can specify an interface you want to listen on, such as -i eth0.
- A command such as ip address show (or merely ip a s) would list the available network interfaces. 
- ![alt text](images/image-46.png)
 
Save the Captured Packets: -w FILE

- This can be achieved by saving to a file using -w FILE. The file extension is most commonly set to .pcap.
- The saved packets can be inspected later using another program, such as Wireshark.
- You won’t see the packets scrolling when you choose the -w option.
 
Read Captured Packets from a File: -r FILE

- This is very useful for learning about protocol behaviour.
- You can capture network traffic over a suitable time frame to inspect a specific protocol
- it might be a packet capture file that contains a network attack that took place, and you inspect it to analyze the attack.
 
Limit the Number of Captured Packets: -c COUNT

- Without specifying a count, the packet capture will continue till you interrupt it, for example, by pressing CTRL-C. 
 
Don’t Resolve IP Addresses and Port Numbers: -n, -nn

- Tcpdump will resolve IP addresses and print friendly domain names where possible.
- To avoid making such DNS lookups, you can use the -n argument.
- Similarly, if you don’t want port numbers to be resolved, you can use the -nn to stop both DNS and port number lookups.
- ![alt text](images/image-47.png)
 
Produce (More) Verbose Output: -v, -vv, -vvv

- If you want to print more details about the packets, you can use -v to produce a slightly more verbose output. 
- The -vv will produce more verbose output; the -vvv will provide even more verbosity
   

Summary and Examples:

![alt text](images/image-48.png)

Consider the following examples:

- tcpdump -i eth0 -c 50 -v captures and displays 50 packets by listening on the eth0 interface, which is a wired Ethernet, and displays them verbosely.
- tcpdump -i wlo1 -w data.pcap captures packets by listening on the wlo1 interface (the WiFi interface) and writes the packets to data.pcap. It will continue till the user interrupts the capture by pressing CTRL-C.
- tcpdump -i any -nn captures packets on all interfaces and displays them on screen without domain name or protocol resolution.
    
Filtering Expressions:

- Just like in a social gathering, you don’t try to listen to everyone at the same time; you would rather give your attention to a specific person or conversation
 
Filtering by Host: host IP, host HOSTNAME

- Let’s say you are only interested in IP packets (ip addresses), use filter by arp
- You can easily limit the captured packets to this host using host IP or host HOSTNAME
- In the terminal below, we capture all the packets exchanged with example.com and save them to http.pcap.
- It is important to note that capturing packets requires you to be logged-in as root or to use sudo.
- ![alt text](images/image-49.png)
- If you want to limit the packets to those from a particular source IP address or hostname, you must use src host IP or src host HOSTNAME.
- Similarly, you can limit packets to those sent to a specific destination using dst host IP or dst host HOSTNAME.
   

Filtering by Port:

- If you want to capture all DNS traffic, you can limit the captured packets to those on port 53.
- Remember that DNS uses UDP and TCP ports 53 by default
- ![alt text](images/image-50.png)
- In the above example, we captured all the packets sent to or from a specific port number.
- You can limit the packets to those from a particular source port number or to a particular destination port number using src port PORT_NUMBER and dst port PORT_NUMBER, respectively.
   

Filtering by Protocol: ip, ip6, udp, tcp, and icmp

- You can limit your packet capture to a specific protocol; examples include: ip, ip6, udp, tcp, and icmp.
- We can see an ICMP echo request and reply, which is a possible indication that someone is running the ping command
- There is also an ICMP time exceeded; this might be due to running the traceroute command 
- ![alt text](images/image-51.png)
 
Logical Operators: and, or, not
 
Summary and Examples:

![alt text](images/image-52.png)

Consider the following examples:

- tcpdump -i any tcp port 22 listens on all interfaces and captures tcp packets to or from port 22, i.e., SSH traffic.
- tcpdump -i wlo1 udp port 123 listens on the WiFi network card and filters udp traffic to port 123, the Network Time Protocol (NTP).
- tcpdump -i eth0 host example.com and tcp port 443 -w https.pcap will listen on eth0, the wired Ethernet interface and filter traffic exchanged with example.comthat uses tcp and port 443. In other words, this command is filtering HTTPS traffic related to example.com.
    
Advanced Filtering:

- in any real-life situation, we would need to filter through thousands or even millions of packets.
- It is indispensable to be able to express the exact packets to display.
- For example, we can limit the displayed packets to those smaller or larger than a certain length:
    - Greater LENGTH
    - Less LENGTH
- We recommend you check the pcap-filter manual page by issuing the command man pcap-filter
- for the purposes of this room, we will focus on one advanced option that allows you to filter packets based on the TCP flags. 
- Understanding the TCP flags will make it easy to build on this knowledge and master more advanced filtering techniques.
   

Binary Operations: &, |, !
   

Header Bytes:

- How can we tell Tcpdump to filter packets based on the contents of protocol header bytes?
- Using pcap-filter, Tcpdump allows you to refer to the contents of any byte in the header using the following syntax proto[expr:size], where:
    - proto refers to the protocol. For example, arp, ether, icmp, ip, ip6, tcp, and udp refer to ARP, Ethernet, ICMP, IPv4, IPv6, TCP, and UDP respectively.
    - expr indicates the byte offset, where 0 refers to the first byte.
    - size indicates the number of bytes that interest us, which can be one, two, or four. It is optional and is one by default.
- we will focus on filtering TCP packets based on the set TCP flags.
- You can use tcp[tcpflags] to refer to the TCP flags field. The following TCP flags are available to compare with:
    - tcp-syn TCP SYN (Synchronize)
    - tcp-ack TCP ACK (Acknowledge)
    - tcp-fin TCP FIN (Finish)
    - tcp-rst TCP RST (Reset)
    - tcp-push TCP Push
- Examples:
    - tcpdump "tcp[tcpflags] == tcp-syn" to capture TCP packets with **only** the SYN (Synchronize) flag set, while all the other flags are unset.
    - tcpdump "tcp[tcpflags] & tcp-syn != 0" to capture TCP packets with **at least** the SYN (Synchronize) flag set.
    - tcpdump "tcp[tcpflags] & (tcp-syn|tcp-ack) != 0" to capture TCP packets with **at least** the SYN (Synchronize) **or** ACK (Acknowledge) flags set.
   

Displaying Packets:

- Tcpdump is a rich program with many options to customize how the packets are printed and displayed.
- We have selected to cover the following five options:
    - -q: Quick output; print brief packet information
    - -e: Print the link-level header
    - -A: Show packet data in ASCII
    - -xx: Show packet data in hexadecimal format, referred to as hex
    - -X: Show packet headers and data in hex and ASCII
 
Brief Packet Information:

- If you prefer shorter output lines, you can opt for “quick” output with -q
- ![alt text](images/image-53.png)
- shows the timestamp, along with the source and destination IP addresses and source and destination port numbers.
 
Displaying Link-Level Header:

- If you are on an Ethernet or WiFi network and want to include the MAC addresses in Tcpdump output, all you need to do is to add -e.
- This is convenient when you are learning how specific protocols, such as ARP and DHCP function.
- It can also help you track the source of any unusual packets on your network.
- ![alt text](images/image-54.png)

Displaying Packets as ASCII:

- ![alt text](images/image-55.png)
 
Displaying Packets in Hexadecimal Format:

- ![alt text](images/image-56.png)
 
Best of Both Worlds: hex & ASCII

- ![alt text](images/image-57.png)
   

Summary:

- ![alt text](images/image-58.png)
 
- Along with Wireshark and Tshark, Tcpdump is an excellent tool for better understanding networking protocols

---
_@kayShahbaaz_