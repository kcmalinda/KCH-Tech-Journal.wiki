_****Custom GPO****_

Like in the previous lab: ADDS + Group Policy, we created another custom GPO (3 in total). Custom GPOs are useful for checking if a file or software exists, starting or stopping a service during login, startup, and more. 

2.  The codes and scripts that were used in this lab are screenshotted and posted into the document below. gpresult /r, was a command that was run a lot to see the policy information for a remote user and computer. gpupdate /force was also used to update Group Policy settings. gpresult /r/scope:computer is used to display GPOs that were applied to that specific computer.  

3. There was something wrong with getLastLogin GPO, but after re-making it, it finally worked. 


[LAB-11](https://docs.google.com/document/d/1VA_s_gU0_XKLiE03tOTNk4gt0zCm5XQxslypddA5q8I/edit?usp=sharing)
