# Nmap The Basics

- First, How we can discover other live devices on this network or on other networks.
- Second, how we can find out the network services running on these live devices; examples include SSH and web servers.
   

Host Discovery: Who Is Online: nmap -sn, nmap -sl

-  Nmap uses multiple ways to specify its targets:
    - IP range using -: If you want to scan all the IP addresses from 192.168.0.1 to 192.168.0.10, you can write 192.168.0.1-10
    - IP subnet using /: If you want to scan a subnet, you can express it as 192.168.0.1/24, and this would be equivalent to 192.168.0.0-255
    - Hostname: You can also specify your target by hostname, for example, example.thm
- to discover the online hosts on a network. Nmap offers the -sn option, i.e., ping scan. However, don’t expect this to be limited like ping
![alt text](images/image-59.png)
- When scanning a directly connected network, Nmap starts by sending ARP requests. When a device responds to the ARP request, Nmap labels it with “Host is up”.
- we can have more control over how Nmap discovers live hosts such as -PS[portlist], -PA[portlist], -PU[portlist] for TCP SYN, TCP ACK, and UDP discovery via the given ports. However, this is beyond the scope of this room.
-  Nmap offers a list scan with the option -sL. This scan only lists the targets to scan without actually scanning them.
- For example, nmap -sL 192.168.0.1/24 will list the 256 targets that will be scanned.
- This option helps confirm the targets before running the actual scan.
      

Port Scanning: Who Is Listening:

- we want to discover the network services listening on these live hosts.
- By network service, we mean any process that is listening for incoming connections on a TCP or UDP port.
- Common network services include web servers, which usually listen on TCP ports 80 and 443, and DNSservers, which typically listen on UDP (and TCP) port 53.
 
Scanning TCP Ports:  
Connect Scan: nmap s-T

- The connect scan can be triggered using -sT
- If the TCP port turns out to be open and Nmapconnects successfully, Nmap will tear down the established connection.
- ![alt text](images/image-60.png)
- In the part marked with 1, you can see how the TCP three-way handshake was completed and later torn down with a TCP RST-ACK packet by Nmap
 
SYN Scan (Stealth): nmap -sS

- you can select the SYN scan using the -sS flag.
- ![alt text](images/image-61.png)
   

Scanning UDP Ports: nmap -sU

- Although most services use TCP for communication, many use UDP. Examples include DNS, DHCP, NTP (Network Time Protocol), SNMP (Simple Network Management Protocol), and VoIP (Voice over IP). 
- UDP does not require establishing a connection and tearing it down afterwards. 
- ![alt text](images/image-62.png)
 
Limiting the Target Ports:

- Nmap scans the most common 1,000 ports by default.
    - -F is for Fast mode, which scans the 100 most common ports (instead of the default 1000).
    - -p[range] allows you to specify a range of ports to scan. For example, -p10-1024 scans from port 10 to port 1024, while -p-25 will scan all the ports between 1 and 25.
    - Note that -p- scans all the ports and is equivalent to -p1-65535 and is the best option if you want to be as thorough as possible.
 
Summary:

- ![alt text](images/image-63.png)
      

Version Detection: Extract More Information: -O

- You can enable OS detection by adding the -O option
- ![alt text](images/image-64.png)

Service and Version Detection: -sV

- You discovered several open ports and want to know what services are listening on them. -sV enables version detection.
- ![alt text](images/image-65.png)
- What if you can have both -O, -sV and some more in one option? That would be -A. This option enables OS detection, version scanning, and traceroute, among other things.
 
Forcing the Scan: -Pn

- When we run our port scan, such as using -sS, there is a possibility that the target host does not reply during the host discovery phase (e.g. a host doesn’t reply to ICMP requests).
- Consequently, Nmap will mark this host as down and won’t launch a port scan against it.
- We can ask Nmap to treat all hosts as online and port scan every host, including those that didn’t respond during the host discovery phase.
- This choice can be triggered by adding the -Pn option.
 
Summary:

- ![alt text](images/image-66.png)
      

Timing: How Fast is Fast: nmap -T0 ,T1, T2, T3, T4, T5

- Running your scan at its normal speed might trigger an IDS or other security solutions. It is reasonable to control how fast a scan should go. 
- Nmap gives you six timing templates, and the names say it all: paranoid (0), sneaky (1), polite (2), normal (3), aggressive (4), and insane (5).
- You can pick the timing template by its name or number. For example, you can add -T0 (or -T 0) or -T paranoid to opt for the slowest timing.
- parallel service probes:
    - The number of parallel probes can be controlled with --min-parallelism \<numprobes\> and --max-parallelism \<numprobes\>
    - If the network is performing poorly, i.e., dropping packets, the number of parallel probes might fall to one; furthermore, if the network performs flawlessly, the number of parallel probes can reach several hundred.
- Packet rate:
    - --min-rate \<number\> and --max-rate \<number\>, can control the minimum and maximum rates at which nmap sends packets.
    - The rate is provided as the _number of packets per second_. 
- Timeout:
    -  --host-timeout \<time\>
    - This option specifies the maximum time you are willing to wait, and it is suitable for slow hosts or hosts with slow network connections.
 
Summary:

- ![alt text](images/image-67.png)
      

Output: Controlling What You See:

- Showing additional information while a scan takes place
- Choosing the file format to save the scan report
 
Verbosity and Debugging: -v

- sometimes you might be interested in more real-time information about the scan progress.
- The best way to get more updates about what’s happening is to enable verbose output by adding -v
- In the terminal output below, we can see how Nmap is moving from one stage to another: ARP ping scan, parallel DNS resolution, and finally, SYN stealth scan for every live host.
- ![alt text](images/image-68.png)
- Most likely, the -v option is more than enough for verbose output;
- however, if you are still unsatisfied, you can increase the verbosity level by adding another “v” such as -vv or even -vvvv.
- You can also specify the verbosity level directly, for example, -v2 and -v4
- If all this verbosity does not satisfy your needs, you must consider the -d for debugging-level output. 
- Similarly, you can increase the debugging level by adding one or more “d”. The maximum level is -d9
 
Saving Scan Report:

- Nmap gives us various formats. The three most useful are normal (human-friendly) output, XML output, and grepable output, in reference to the grep command.
-  You can select the scan report format as follows:
    - -oN \<filename\> - Normal output
    - -oX \<filename\> - XML output
    - -oG \<filename\> - grep-able output (useful for grep and awk)
    - -oA \<basename\> - Output in all major formats
- In the terminal below, we can see an example of using the -oA option. It resulted in three reports with the extensions nmap, xml, and gnmap for normal, XML, and grep-able output.
- ![alt text](images/image-69.png)
    
Conclusion and Summary:

- It is worth noting that it is best to run Nmap with sudo privileges so that we can make use of all its features.
- The table below lists most of the options we explained in this room to help you review and remember them.

![alt text](images/image-70.png)

---
_@kayShahbaaz_