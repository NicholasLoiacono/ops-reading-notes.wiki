### This topic matters as it relates to what I am studying in this module, because I will be controlling my Lab computer over a remote desktop connection. Additionally, it is beneficial to know that it can be done using an RDP (without needing to be connected to the same network.

##### Things I want to know more about:
- ###### I would like to know more about how to utilize RDP without needing to be connected to the same home network. It would be beneficial to set this connection up on my grandmother's computer and have the ability to remotely take over her computer to fix any issues she is having rather than drive all the way to her house for a simple fix.


#### **SSH Protocol**

1. What is the Secure Shell (SSH) Protocol?
* The website has a clear understanding of what it is. "The SSH protocol (also referred to as Secure Shell) is a method for secure remote login from one computer to another. It provides several alternative options for strong authentication, and it protects communications security and integrity with strong encryption" (Ylonen, 1996). It is basically what we are doing with RDP. 

2. What are the typical uses of the SSH protocol?
> * Ylonen (1996) shares: The protocol is used in corporate networks for:

> providing secure access for users and automated processes.

> interactive and automated file transfers.

> issuing remote commands.

> managing network infrastructure and other mission-critical system components.

3. How does the SSH protocol work?
> * The client first establishes a connection by contacting the server. The setup process is mainly set at the pace of the client.

> The server then sends the client a server key cryptography in order to verify the identity of the server.

> The client then maintains communication with the server to continue the setup process of parameters and open source channeling.

> Finally, the client will use a user login to enter the server host operating system.

4. How is the data kept safe when transmitted between the SSH client and server?
* "The SSH protocol uses strong symmetric encryption and hashing algorithms to ensure the privacy and integrity of the data that is exchanged between the client and server" (Ylonen, 1996).

5. What is SFTP?
* It stands for SSH File Transfer Protocal, and "is probably the most widely used secure file transfer protocol today" (Ylonen, 1996).

#### **What is RDP? And how to use it**

1. What is Windows Remote Desktop Connection?
* Stockton (2022) shares:
The Windows Remote Desktop Connection tool gives users the ability to connect to a remote Windows PC or server over the internet or on a local network, giving them full access to the tools and software installed on it. This is made possible by Microsoft’s own Remote Desktop Protocol (or RDP for short).

2. What is RDP?
* It stands for Remote Desktop Protocol and it "allows remote users to see and use Windows on a device in another location" (Stockton, 2022). Basically, I can use another computers mouse and keyboard without needing to be connected to the same Network that they are.

3. What is the RDP port number?
* TCP/UDP port 3389

### **References**
Stockton, B. (2022, October 20). _What is RDP? And how to use it_. Comparitech. [comparitech.com](https://www.comparitech.com/net-admin/what-is-rdp/)
>
Ylonen, T. (1996). _SSH protocol – secure remote login and file transfer_ SSH Academy. [SSH](https://www.ssh.com/academy/ssh/protocol)