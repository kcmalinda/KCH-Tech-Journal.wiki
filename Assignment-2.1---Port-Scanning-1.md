With bash - single host single port
💡You will not always have tools on target, so a few other methods using native commands will also be introduced.

***
**Target IP addresses used:**

* 10.0.5.2-10.0.5.50
* Output:![{89FC05F3-4F22-4A56-B5D3-79DE631FE18B}](https://github.com/user-attachments/assets/45f73ff2-a7d5-489b-886c-a42f786a4d80)

***
**My tcp Ports**

* 80 (HTTP), 443 (HTTPS/HTTP over SSL), 464 (Kerberos), 514 (rsyslog), 587 (SMTP), 902 (VMWare server)
* Output: ![{B36852D3-08DA-4B60-AAB0-F7B967EF4169}](https://github.com/user-attachments/assets/d3d35a6a-0f54-4fc2-b863-91b3a52682f9)


***
**Port scanner.sh**

![{C9DD32B7-1572-402C-B5C6-212C47EECD1E}](https://github.com/user-attachments/assets/0f9cbde3-f624-4396-809d-026cafc8c774)

Command (after saving the sh file): 
Sudo chmod +x portscanner.sh

* Output: 
![{328E8FED-9609-4773-A712-E4F5A80FBE40}](https://github.com/user-attachments/assets/7256cd69-22d1-4b1b-a406-fb8911925581)


***

## **Commands used:**

* Bash -c “echo >/dev/tcp/10.0.5.21/80”
* cat mytarget.txt
* cat tcpports.txt
* nmap 10.0.5.31 
* sudo nmap 10.0.5.31 -p 3389 _(specifying the port)_
* sudo nmap -Pn 10.0.5.31 -p 3389 _(limiting NMAP's host discovery with -Pn)_


