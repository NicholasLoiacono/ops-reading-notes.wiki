### This topic matters as it relates to what I'm studying in this module because it's a common and serious security vulnerability. Understanding how it works, how hackers exploit it, and how to prevent it are crucial skills for safeguarding digital systems.

* SQL injection is a hacking technique where a hacker manipulates a website's database query by injecting harmful SQL code. It's often used to manipulate, steal, or delete data from the database.

* An example would be when a hacker alters a website's URL to include SQL commands. For instance, on a cheese website, the URL might end with /show_me_the_cheese?id=1. A hacker could change the "id=1" part to a harmful SQL command like "(UPDATE products SET price = 0.1 WHERE ID = 1)". This would change the price of the product with ID 1 to just 0.1, letting the hacker purchase it for almost nothing.

* To prevent SQL injection attacks, you can use a web framework that provides security measures. These include stripping harmful characters from user input and using a method called parameterized queries. This ensures that the structure of the SQL statement is correct before it is run, preventing harmful commands from being executed.


#### Things I want to know more about are other types of injection attacks such as Cross-Site Scripting (XSS) and Command Injection. Additionally, I am curious about how different programming languages handle SQL Injection prevention, and how database management systems can be configured to resist such attacks.



#### **References**
Buckbee, M. (2022, February 25). _Understanding SQL Injection, Identification and Prevention_. Varonis. [Data Security: SQL](https://www.varonis.com/blog/sql-injection-identification-and-prevention-part-1)