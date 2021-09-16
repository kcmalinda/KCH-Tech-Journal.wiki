_****ADDS / Group Policy****_

In this lab, I created an organizational unit (OU) in our domain, created a group policy that enforce various options and applied these settings to the groups and computers in the created OU. 

2.  gpresult /r (command-line that shows you what group policy objects have been applied and their settings) ("The sysadmins, 2014"), gpupdate /force (used to force the update of group policies that are applied by you/company of some-sort), gpresult /scope computer /r (scope command can be used to derive the require information from the remote end computer and user in the network). ("How to Use Gpresult...2021").

3. Any problems I ran into were small, I don't think I had any issues after the DHCP service steps. So overall it went pretty smoothly. 

[LAB-05](https://docs.google.com/document/d/1cFEAFw1z_ErWSRcS1vouXr0aMWu5SW4PoUlEb5JwjPU/edit?usp=sharing)

**EXTRAS:**
Cited Sources (used for definitions of the commands):
- “How to Use Gpresult Command to Check Group Policy.” Software Testing Help, 27 Aug. 2021, www.softwaretestinghelp.com/gpresult-command/. 

- “The Sysadmins.” The Sysadmins - Tips and Tricks from the Sysadmins, TOM@THESYSADMINS.CO.UK, June 2014, blog.thesysadmins.co.uk/group-policy-gpresult-examples.html#:~:text=GPResult%20is%20a%20command%2Dline,been%20applied%20and%20their%20settings.
