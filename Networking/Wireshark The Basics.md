# Wireshark The Basics

- Wireshark is an open-source, cross-platform network packet analyser tool capable of sniffing and investigating live traffic and inspecting packet captures (PCAP).
- It is commonly used as one of the best packet analysis tools
- Wireshark is one of the most potent traffic analyser tools available in the wild. There are multiple purposes for its use:
    - Detecting and troubleshooting network problems, such as network load failure points and congestion.
    - Detecting security anomalies, such as rogue hosts, abnormal port usage, and suspicious traffic.
    - Investigating and learning protocol details, such as response codes and payload data. 
- Wireshark is not an Intrusion Detection System (IDS). It only allows analysts to discover and investigate the packets in depth. It also doesn't modify packets; it reads them.
- Hence, detecting any anomaly or network problem highly relies on the analyst's knowledge and investigation skills. - **Capture Filter and Interfaces:**
    - **Capture filters and available sniffing points (network interfaces).** 
    - **The network interface is the connection point between a computer and a network.**
    - **The software connection (e.g., lo, eth0 and ens33) enables networking hardware.**
- ![alt text](images/image-22.png)
    
**Loading** **PCAP** **Files:**
- ![alt text](images/image-23.png)
- ![alt text](images/image-24.png)
- ![alt text](images/image-25.png)
    
**Colouring Packets:**
![alt text](images/image-26.png)

**Traffic Sniffing:**
![alt text](images/image-27.png)

**Merge** **PCAP** **Files:**
![alt text](images/image-28.png)

**Packet Dissection/ protocol dissection:**

- **investigates packet details by decoding available protocols and fields**
- **Wireshark supports a long list of protocols for dissection, and you can also write your dissection scripts.**
- ![alt text](images/image-29.png)
    
**Packet Navigation:**

- **Go to Packet**
![alt text](images/image-30.png)
   

**Find Packets**

- **There are two crucial points in finding packets.**
    - **The first is knowing the input type. This functionality accepts four types of inputs (Display filter, Hex, String and Regex). String and regex searches are the most commonly used search types.** 
    - **The second point is choosing the search field.**
    - **You can conduct searches in the three panes (packet list, packet details, and packet bytes), and it is important to know the available information in each pane to find the event of interest.** 
- ![alt text](images/image-31.png)
    
**Mark Packets:**

- **You can find/point to a specific packet for further investigation by marking it.**
- **It helps analysts point to an event of interest or export particular packets from the capture.**
- **Marked packets will be shown in black regardless of the original colour representing the connection type.**
- **Note that marked packet information is renewed every file session, so marked packets will be lost after closing the capture file.** 
- ![alt text](images/image-32.png)
    
**Packet Comments**

- **Unlike packet marking, the comments can stay within the capture file until the operator removes them.**
- ![alt text](images/image-33.png)
    
**Export Packets:**

- **it is necessary to separate specific packages from the file and dig deeper to resolve an incident.** 
- **This functionality helps analysts share the only suspicious packages (decided scope).** 
- **Thus redundant information is not included in the analysis process.**
- ![alt text](images/image-34.png)
    
**Export Objects (Files):**

- **Wireshark can extract files transferred through the wire.**
- **For a security analyst, it is vital to discover shared files and save them for further investigation.**
- **Exporting objects are available only for selected protocol's streams (DICOM,** **HTTP****, IMF,** **SMB** **and TFTP).**
- ![alt text](images/image-35.png)
    
**Time Display Format:**

- **Wireshark lists the packets as they are captured, so investigating the default flow is not always the best option.**
- **By default, Wireshark shows the time in "Seconds Since Beginning of Capture".**
- **the common usage is using the** **UTC** **Time Display Format for a better view.**
- ![alt text](images/image-36.png)
- ![alt text](images/image-37.png)

**Expert Info:**

- **Wireshark also detects specific states of protocols to help analysts easily spot possible anomalies and problems.**
- **Note that these are only suggestions, and there is always a chance of having false positives/negatives.**
- ![alt text](images/image-38.png)
- ![alt text](images/image-39.png)

- **Frequently encountered information groups are listed in the table below. You can refer to Wireshark's official documentation for more information on the expert information entries.**
- ![alt text](images/image-40.png)
      

**Packet Filtering:**

- **Wireshark has a powerful filter engine that helps analysts to narrow down the traffic and focus on the event of interest.**
- **Wireshark has two types of filtering approaches: capture and display filters.**
    - **Capture filters are used for "capturing" only the packets valid for the used filter.**
    - **Display filters are used for "viewing" the packets valid for the used filter.**
- there are two different ways to filter traffic and remove the noise from the capture file.
    - The first one uses queries
    - and the second uses the right-click menu
- Wireshark provides a powerful GUI, and there is a golden rule for analysts who don't want to write queries for basic tasks: **"If you can click on it, you can filter and copy it"**.
 
Apply as Filter:

- This is the most basic way of filtering traffic
- ![alt text](images/image-41.png)
   

Conversation filter :

- When you use the "Apply as a Filter" option, you will filter only a single entity of the packet. This option is a good way of investigating a particular value in packets.
- However, suppose you want to investigate a specific packet number and all linked packets by focusing on IP addresses and port numbers. In that case, the "Conversation Filter" option helps
- ![alt text](images/image-42.png)
   

Colourise Conversation:

- This option is similar to the "Conversation Filter" with one difference. It highlights the linked packets without applying a display filter and decreasing the number of viewed packets. T
- his option works with the "Colouring Rules" option ad changes the packet colours without considering the previously applied colour rule.
- ![alt text](images/image-43.png)
   
Apply as Column:

![alt text](images/image-44.png)

Follow Stream:

- Wireshark displays everything in packet portion size.
- However, it is possible to reconstruct the streams and view the raw traffic as it is presented at the application level.
- Following the protocol, streams help analysts recreate the application-level data and understand the event of interest.
- It is also possible to view the unencrypted protocol data like usernames, passwords and other transferred data.
- ![alt text](images/image-45.png)
- Streams are shown in a separate dialogue box; packets originating from the server are highlighted with blue, and those originating from the client are highlighted with red.
- Once you follow a stream, Wireshark automatically creates and applies the required filter to view the specific stream.
- Remember, once a filter is applied, the number of the viewed packets will change
- You will need to use the "**X** **button**" located on the right upper side of the display filter bar to remove the display filter and view all available packets in the capture file.

---
_@kayShahbaaz_