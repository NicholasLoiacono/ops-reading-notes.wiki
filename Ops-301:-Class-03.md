### This topic matters as it relates to what I'm studying in this module because we are currently focused on IP addresses and how to properly isolate them or utilize them for nmap commands or netstat commands.

#### CIDR notation is a way of representing a CIDR block (IP addresses) and their associated network prefixes in a compact and standardized format. CIDR notation is also used for creating a VPC or Subnet on AWS or another cloud provider. CIDR block refers to a range of IP addresses specified using CIDR notation.
#### There are four octets found in an IPv4 address, each containing a value between 0 and 255. So all four octets together add up to 32 bits, for a range of 0.0.0.0–255.255.255.255
#### Using the decimal system, the range of numbers found in an octet is from 0 to 255.
#### In an IPv4 address the final digit after the “/” represents how many bits make up the mask.
#### As you can see, the larger the mask, the smaller the range. So 10.0.0.0/24 will give us a range of 10.0.0.0–10.0.0.255, which is just 256 (or 2⁸) IP addresses. The final digit "/24" indicates that the first 24 bits of the address are used to represent the network prefix, leaving 8 bits for the host address.

#### Network segmentation is the practice of dividing a computer network into separate zones using devices like bridges, switches and routers. This approach provides several benefits, including limiting access privileges to only those who need it, protecting the network from large-scale cyberattacks, and improving network performance by reducing the number of users in specific zones. It is a discipline that can be implemented both in the data center and on-premises.
#### I do not agree with the statement that network segmentation isn't important as long as the network is using a well-configured firewall. A well-configured firewall alone cannot provide complete security for an organization's network. A firewall can be bypassed, and if all systems are connected to the same network, a security breach on one system can potentially affect all systems. Network segmentation can limit the impact of a breach by containing it within the segment where it originated and minimizing its impact on the rest of the network.
#### A screened subnet, includes the subnetworks that expose externally facing systems – where the handshakes take place on your network. For example, it may include public-facing websites or other resources accessible via the internet. You want to separate things that the public can access from your local area network (LAN) and internal data that needs to be protected.
#### Cameras, ID card scanners, locked doors, and biometrics are examples of physical security measures.

##### Things I want to know more about are IP adresses and all of the fine details behind every single intricacy that it entails. I thought I knew almost everything about them, but I just keep learning that there is more and more and more.

#### **References**
Landsberger, D. (2020, October 23). _What Is Network Segmentation and Why It Matters?_. CompTIA. [Network Segmentation](https://www.comptia.org/blog/security-awareness-training-network-segmentation)
>
Nicholas, M. (2018, August 15). _CIDR Block Notation Explained in 2 Minutes_. Medium. [CIDR Block Notation](https://medium.com/@ethicalentrepreneur/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15)