_****A Deeper Look at DNS****_

In this lab, I created an organizational unit (OU) in our domain, created a group policy that enforce various options and applied these settings to the groups and computers in the created OU. 

2.  gpresult /r (command-line that shows you what group policy objects have been applied and their settings) ("The sysadmins, 2014"), gpupdate /force (used to force the update of group policies that are applied by you/company of some-sort), gpresult /scope computer /r (scope command can be used to derive the require information from the remote end computer and user in the network). ("How to Use Gpresult...2021").

3. Any problems I ran into were small, I don't think I had any issues after the DHCP service steps. So overall it went pretty smoothly. 

[LAB-06](https://docs.google.com/document/d/1KL402F6x2DNa-2W_UHuuNjc3yc5wJPeuTNXoZVGmjRc/edit?usp=sharing)