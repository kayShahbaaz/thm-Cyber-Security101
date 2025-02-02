# Active Directory Basics

- Microsoft's Active Directory is the backbone of the corporate world.
- It simplifies the management of devices and users within a corporate environment.
- Windows domain is a group of users and computers under the administration of a given business.
- The main idea behind a domain is to centralise the administration of common components of a Windows computer network in a single repository called Active Directory (AD).
- The server that runs the Active Directory services is known as a Domain Controller (DC).
- ![alt text](images/image.png)
- The main advantages of having a configured Windows domain are:
    - Centralised identity management
    - Managing security policies    

**ADDS:**

- The core of any Windows Domain is the **Active Directory Domain Service (****AD** **DS)**.
- This service acts as a catalogue that holds the information of all of the "objects" that exist on your network.
- Amongst the many objects supported by AD, we have users, groups, machines, printers, shares and many others. 
- Users:
    - Most common object types.
    - Two types:
        - **People**
        - **Services:** you can also define users to be used by services like IIS or MSSQL.
- **Machines:**
    - **The machine accounts themselves are local administrators on the assigned computer**
    - **Machine Account passwords are automatically rotated out and are generally comprised of 120 random characters.**
    - **The machine account name is the computer's name followed by a dollar sign**
    - **For example, a machine named DC01 will have a machine account called DC01$.**
- **Security Groups:**
    - **Groups can have both users and machines as members.**
    - **If needed, groups can include other groups as well.**
    - **Several groups are created by default in a domain that can be used to grant specific privileges to users.**
    - **As an**
    - **example, here are some of the most important groups in a domain:**
    - ![alt text](images/image-2.png)
 
**Organizational Units (Ous):**

- **This will open up a window where you can see the hierarchy of users, computers and groups that exist in the domain.**
- **These objects are organised in Organizational Units (OUs) which are** **container** **objects that allow you to classify users and machines.**
- **OUs are mainly used to define sets of users with similar policing requirements. The people in the Sales department of your organisation are likely to have a different set of policies applied than the people in IT, for example.**
- **Keep in mind that a user can only be a part of a single** **OU** **at a time.**
- ![alt text](images/image-3.png)
- there are other default containers apart from the THM OU. These containers are created by Windows automatically and contain the following:
    - **Builtin:** Contains default groups available to any Windows host.
    - **Computers:** Any machine joining the network will be put here by default. You can move them if needed.
    - **Domain Controllers:** Default OU that contains the DCs in your network.
    - **Users:** Default users and groups that apply to a domain-wide context.
    - **Managed Service Accounts:** Holds accounts used by services in your Windows domain.
 
**Security Groups vs Ous:**

- **OUs** are handy for **applying policies** to users and computers, which include specific configurations that pertain to sets of users depending on their particular role in the enterprise. Remember, a user can only be a member of a single OU at a time, as it wouldn't make sense to try to apply two different sets of policies to a single user.
- **Security Groups**, on the other hand, are used to **grant permissions over resources**. For example, you will use groups if you want to allow some users to access a shared folder or network printer. A user can be a part of many groups, which is needed to grant access to multiple resources.
 
**Delegation:**

- **One of the nice things you can do in** **AD** **is to give specific users some control over some OUs. This process is known as delegation and allows you to grant users specific privileges to perform advanced tasks on OUs without needing a Domain Administrator to step in.**
   

**Managing Computers in AD:**

![alt text](images/image-4.png)

**1. Workstations**

- Workstations are one of the most common devices within an Active Directory domain.
- Each user in the domain will likely be logging into a workstation.
- This is the device they will use to do their work or normal browsing activities. These devices should never have a privileged user signed into them.

**2. Servers**

- Servers are the second most common device within an Active Directory domain.

3. Domain Controllers

- Domain Controllers are the third most common device within an Active Directory domain.
- Domain Controllers allow you to manage the Active Directory Domain.
- These devices are often deemed the most sensitive devices within the network as they contain hashed passwords for all user accounts within the environment.
   

**Group Policies:**

- **Windows manages such policies through Group Policy Objects (****GPO****).**
- **GPOs are simply a collection of settings that can be applied to OUs.** 
- ![alt text](images/image-5.png)
 
- **GPOs are distributed to the network via a network share called** **SYSVOL, which is stored in the DC**
- **The SYSVOL share points by default to the** **C:\Windows\SYSVOL\sysvol\ directory on each of the DCs in our network.**
   

Creating some GPOs for THM Inc.:  
As part of our new job, we have been tasked with implementing some GPOs to allow us to:

1. Block non-IT users from accessing the Control Panel.
2. Make workstations and servers lock their screen automatically after 5 minutes of user inactivity to avoid people leaving their sessions exposed.
 
- If you created and linked the GPOs, but for some reason, they still don't work, remember you can run gpupdate /force to force GPOs to be updated.
   

**Authentication Methods:**

- Two protocols can be used for network authentication in windows domains:
- **Kerberos****:** Used by any recent version of Windows. This is the default protocol in any recent domain.
- **NetNTLM:** Legacy authentication protocol kept for compatibility purposes, obsolete.
 
Kerberos Authentication:

- Kerberos authentication is the default authentication protocol for any recent version of Windows. Users who log into a service using Kerberos will be assigned tickets
- ![alt text](images/image-6.png)
- ![alt text](images/image-7.png)
- ![alt text](images/image-8.png)

NetNTLM Authentication:

- NetNTLM works using a challenge-response mechanism. The entire process is as follows:
- ![alt text](images/image-9.png)
   

**Trees, Forests and Trusts:**

- So far, we have discussed how to manage a single domain, the role of a Domain Controller and how it joins computers, servers and users.
- As companies grow, so do their networks. Having a single domain for a company is good enough to start, but in time some additional needs might push you into having more than one.
 
Trees:
![alt text](images/image-10.png) 
- A new security group needs to be introduced when talking about trees and forests. The **Enterprise Admins** group will grant a user administrative privileges over all of an enterprise's domains
 
Forests:
- The domains you manage can also be configured in different namespaces. Suppose your company continues growing and eventually acquires another company called MHT Inc.
- ![alt text](images/image-11.png)
 
Trust Relationships:
- a user at THM UK might need to access a shared file in one of MHT ASIA servers. For this to happen, domains arranged in trees and forests are joined together by **trust relationships**.
- The simplest trust relationship that can be established is a **one-way trust relationship**. In a one-way trust, if Domain AAA trusts Domain BBB, this means that a user on BBB can be authorised to access resources on AAA:
- ![alt text](images/image-12.png)
- **Two-way trust relationships** can also be made to allow both domains to mutually authorise users from the other. By default, joining several domains under a tree or a forest will form a two-way trust relationship.
- It is important to note that having a trust relationship between domains doesn't automatically grant access to all resources on other domains. Once a trust relationship is established, you have the chance to authorise users across different domains, but it's up to you what is actually authorised or not.
 
- to know how attackers can take advantage of common AD misconfigurations and other AD hacking techniques, the [Compromising Active Directory module](https://tryhackme.com/module/hacking-active-directory) is the way to go.

---
_@kayShahbaaz_