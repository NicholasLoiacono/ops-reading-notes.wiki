### This topic matters as it relates to what I'm studying in this module because it's often used to exploit weaknesses in Windows security, specifically relating to authentication protocols. I would study its functionality and use as a way to understand real-world security threats, and to develop measures to safeguard against such attacks.

* The six credential-gathering techniques that Mimikatz can perform are pass-the-hash, pass-the-ticket, overpass-the-hash (pass-the-key), Kerberoast golden tickets, Kerberoast silver tickets, and pass-the-cache. To explain two, pass-the-hash technique uses the NTLM hash, which Windows used to store password data. Mimikatz passes this hash string to the target computer to log in without needing to crack the actual password. Another technique, the Kerberoast golden tickets, exploits a hidden account called KRBTGT that encrypts all other tickets. A golden ticket provides non-expiring domain admin credentials to any network computer.

* Four ways to defend against Mimikatz attacks include restricting admin privileges, disabling password caching, turning off debug privileges, and configuring additional Local Security Authority (LSA) protections. To explain two, restricting admin privileges limits the access points for an attacker, as only a limited number of users would have the privileges that Mimikatz needs to function. Disabling password caching can help as well, since Windows caches password hashes in their system registry, which Mimikatz can access. By setting Windows to cache zero recent passwords, you reduce the chances of Mimikatz finding a usable password hash.


#### Things I want to know more about are real-world scenarios where Mimikatz was used in significant breaches, how often it is updated, how these updates affect its functionality, and how antivirus and antimalware tools are evolving to better detect and prevent Mimikatz usage.



#### **References**
Buckbee, M. (2023, March 23). _What is Mimikatz? The Beginner's Guide_. Varonis. [Data Security: Mimikatz](https://www.varonis.com/blog/what-is-mimikatz)