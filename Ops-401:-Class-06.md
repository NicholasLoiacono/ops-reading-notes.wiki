As the person responsible for the company's file server, you can preserve the three elements of the CIA triad as follows:
Confidentiality: Implement encryption techniques for both data-in-transit and data-at-rest. Use secure protocols like FTPS, HTTPS, SFTP, or WebDAVs for data-in-transit and OpenPGP or other file-level or disk-level encryption methods for data-at-rest. Additionally, enforce strong authentication methods, preferably two-factor authentication, to restrict access to authorized individuals.

Integrity: Utilize hash functions and digital signatures available in secure file transfer protocols such as FTPS, HTTPS, SFTP, and WebDAVs. These mechanisms allow recipients to verify if files received have been tampered with during the transfer process.

Availability: Set up a high availability (HA) cluster, either in an active-passive or active-active configuration. Active-passive involves having one or more failover servers ready to take over if the primary server goes down. Active-active configurations involve two or more servers actively sharing the workload, reducing the risk of server overload and downtime.

Hashing is a process that verifies data integrity by converting a file's content into a fixed-length string of characters, called a hash value or hash. When the original file and the received file both produce the same hash value, it indicates that the file has not been tampered with during transmission. In simple terms, hashing works like a unique fingerprint for a file, allowing you to easily check if the file's content remains the same.

Hashing and encryption are different in the following ways:

Purpose: Hashing is used to verify data integrity, ensuring that the data has not been tampered with during transmission. Encryption, on the other hand, is meant to protect data confidentiality by making it unreadable to unauthorized users.

Reversibility: Encryption is reversible, which means that encrypted data can be decrypted back to its original form using the appropriate decryption key. Hashing is a one-way function, meaning it is nearly impossible to retrieve the original data from the hash value.

Output: Encrypted data usually has a similar length to the original data, while hash functions produce a fixed-length output (hash value) regardless of the input data's size.

References
- https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet
- https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/