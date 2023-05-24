### This topic matters as it relates to what I'm studying in this module because it provides insight into the techniques used by malicious hackers to cover their tracks and evade detection. By understanding log tampering, cybersecurity professionals can develop effective strategies to detect and mitigate these attempts, enhancing their ability to protect systems and networks from unauthorized access and malicious activities.


##### Hackers might want to clear log files to hide their tracks and prevent administrators or security teams from discovering their unauthorized activities. By clearing logs, hackers can remove evidence of their actions, making it difficult for investigators to trace their activities and identify them as the perpetrator.

##### Three methods to clear logs in a Windows system are:
* a) Using the "clearlogs.exe" file: This executable file can be run to clear the security logs on a Windows system, effectively removing traces of hacking activities.
* b) Utilizing Meterpreter: This advanced payload, often used with the Metasploit framework, allows ethical hackers to clear all logs in a Windows system by using the "clearev" command within the Meterpreter command prompt.
* c) Clearing logs through Windows Event Viewer: Even if auditing has been disabled, hackers can clear logs in Windows Event Viewer by navigating to the specific log types they want to clear and selecting the "Clear All Events" option.

##### The four steps in the process of covering tracks are:
* a) Disable auditing: Hackers can disable auditing to prevent the system from logging their activities, eliminating potential evidence trails.
* b) Clearing logs: By clearing logs, hackers remove any existing records of their actions from the system, making it harder for investigators to trace their activities.
* c) Modifying logs: Hackers may modify logs to alter or falsify information, further obscuring their actions and making it challenging for investigators to determine what actually occurred.
* d) Deleting commands: Bash commands used during the hacking process may be stored in a history file. To cover tracks, hackers may delete or modify the history file to eliminate any traces of the commands they executed.


#### Things I want to know more about are how organizations can implement robust logging and monitoring systems to detect and prevent log tampering attempts.



#### **References**
Belding, G. (2019, September 30). _Ethical hacking: Log tampering 101_. Infosec Institute. [Ethical Hacking](https://resources.infosecinstitute.com/topic/ethical-hacking-log-tampering-101/)