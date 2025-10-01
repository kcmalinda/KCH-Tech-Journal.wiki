Milestone 2 is meant for AD installation, vCenter installation and update, and licensing.
Documents used (for installation ad configuration steps): 

- https://docs.google.com/document/d/1SvRtI2K1UF3lgpTUp_p_KTlKsEXbsXOXYDjPVvdyN6Q/edit?usp=sharing
- https://docs.google.com/document/d/1oUx9cB-bK6oYNZHKzS6Ucj2QGjLABUvxUM3aqFcwy04/edit?tab=t.0#heading=h.gjdgxs
- https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1 (Sysprep script)

**Important VM configuration [DC1-350]--> domain controller:**

- Thin provision
- VM NETWORK --> in settings (because we want DHCP address automatically)
- Desktop Experience (when computer is on)

**Important Commands:**

- sconfig (in Windows powershell) --> used for managing and configurating Window Server installations
- Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
- Install-ADDSForest -DomainName "kc.local"
(you can also complete this on Server manager by adding roles under the manage tab). 


**Issues:**

- ![{44AA5E77-F33F-438C-817D-F82EC5AA254C}](https://github.com/user-attachments/assets/b1891f7c-4f76-462a-a380-adb15dcf20ce) Error: Operating system not found 
Solution: upload the ISO file again (go back to step 1): 

- Go to your datastore browser, click into the ISOs folder
Select upload, then navigate to X:\ISOs\F25\SYS-350
Upload WinServer and VCSA ISOs
(ISO IN FILE, UPLOAD IN DATASTORE 1)

- I could not update and install anything on PowerShell (sconfig) [run as Administrator]
Solution: DC01 is automating an IP address of 10.0.17.150 → that is why I cannot download and install any updates/there are no updates available 
I manually put an IP address and the followed with updating and installing all recommended updates. 

- Not a direct issue, but could happen commonly is the date and time forgetting to be set or set incorrectly could cause an issue with any configuration process

- Instead of using Server manager, there was an issue, so I went on PowerShell to complete adding DNS, force add to domain, etc. Using Command: 

Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "kc.local"
Computer will reboot when Forest is done installing

[A] for Yes to all to confirm that kc.local is my domain controller and restarts when operation is complete. 

Lastly, my issue was and still is with the hostname. During the downloading process of VCenter, I was not able to use my hostname (super6.kc.local), so I used my ip address instead. I did check my DNS records on my mgmt box, but everything looks correct.  I will update this when I am able to find out how to fix this error. 
Picture of the error:


<img width="865" height="314" alt="unnamed" src="https://github.com/user-attachments/assets/fd1c05c1-1ae6-4648-9dc0-b1c569e4fe46" />
