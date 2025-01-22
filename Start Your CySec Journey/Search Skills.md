# Search Skills

- "exact phrase": Double quotes indicate that you are looking for pages with the exact word or phrase.
- site:: This operator lets you specify the domain name to which you want to limit your search.
    - site:tryhackme.com success stories.
- The minus sign allows you to omit search results that contain a particular word or phrase.
    - pyramids -tourism or -tourism pyramids.
- filetype:: This search operator is indispensable for finding files instead of web pages.
    - filetype:pdf cyber security.
   

_Specialized Search Engines:_

- Shodan:
    - Let’s start with [Shodan](https://www.shodan.io), a search engine focuses on Internet-connected devices and systems, such as servers, routers, webcams, and IoT devices.
    - It allows you to search for specific types and versions of servers, networking equipment, industrial control systems, and IoT devices.
    - ![alt text](images/image.png)

- Censys:
    - Censys, on the other hand, focuses on Internet-connected hosts, websites, certificates, and other Internet assets. Some of its use cases include enumerating domains in use, auditing open ports and services, and discovering rogue assets within a network. 
    - ![alt text](images/image-1.png)

- VirusTotal
    - provides a virus-scanning service for files using multiple antivirus engines
    - They can even input file hashes to check the results of previously uploaded files.
    - ![alt text](images/image-2.png)

- Have I Been Pwned
    - [Have I Been Pwned](https://haveibeenpwned.com/) (HIBP) does one thing; it tells you if an email address has appeared in a leaked data breach.
    - ![alt text](images/image-3.png)
       
**Vulnerabilities and Exploits:**  
CVE:

- (CVE) program as a dictionary of vulnerabilities
- Each vulnerability is assigned a CVE ID with a standardized format like CVE-2024-29988
- The MITRE Corporation maintains the CVE system
- ![alt text](images/image-4.png)    

Exploit Database:
- exploit a vulnerable system, we might need to find a working exploit code. One resource is the [Exploit Database](https://www.exploit-db.com/).
- The Exploit Database lists exploit codes from various authors; some of these exploit codes are tested and marked as verified.
- ![alt text](images/image-5.png)
 
GitHub:
- [GitHub](https://github.com), a web-based platform for software development, can contain many tools related to CVEs, along with proof-of-concept (PoC) and exploit codes.
- ![alt text](images/image-6.png)

---

_@kayShahbaaz_