
**Overview: **
In Milestone 1, I was able to set up and configure my Super 21 (SuperMicro server and emailed operator credentials). I accessed and installed ESXI 8x on this server and deployed basic services such as networking, firewall, and management virtual machine. 

**Commands/Additional steps taken: **

- There were issues with my IP address, so I had to receive a new IP address: 192.168.3.171 (for my SUPER 21) --> after, download ESXI and remove the USB from Super 21
- Issue with access to ESXi Host client due to IP address, "Someone may have their firewall on DHCP which happens to align exactly with the ESXi assigned IP" As a result of this, my IP was changed to: 192.168.3.233 from 192.168.3.221
- I had a problem with ping anything other than my firewall. The DNS needed to be refreshed/checked because of this problem. Now I can successfully connect/go to other websites on my mgmt01 box. 

**Link to Google document for additional information on the lab:**

https://docs.google.com/document/d/1Gb7aIVoCHdeLUQ1taThO8M7-CdYL0HrX735TkT4HCcE/edit?usp=sharing
