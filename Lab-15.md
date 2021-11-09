_****Working with System Logs and Parsing Threat Intell files****_ (NOT DONE)

A lot of the lab notes are directly on the document below, but in this lab, I installed and configured DHCP SERVER in Windows server 2019, added a new scope (a range of IP addresses that a DHCP server is configured to distribute), and from there on out it was pretty simple. All I did next was put information in from the previous DHCP server into the one I created on ad02, I technically created one on both ad01 and ad02, but ad02 is the correct machine to configure the DHCP server on for this lab. 

2.  The commands that were used most were: ipconfig /release: updates the server's status information and labels the old client IP addresses as available, ipconfig /renew which is used to request a new IP address, and ipconfig /all 

3. I just could not get the remote server administration tools to download on ad02, so I did it on ad01 at first and I still was given the correct outputs, but it was just on the wrong virtual machine for submission.


[LAB-15](https://docs.google.com/document/d/1qUYVI6_0GAcCtdY59xT0XWZ6JVVvOL5BuSFa4jSu2vY/edit?usp=sharing)