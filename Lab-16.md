_****Week 8 - Linux Domain Join****_

In this lab, I installed realmd on my CENTOS machine and joined the domain.

2.  The commands that were used on my mail01 machine were also listed in the document below, but here are the two commands I used for this lab: 

****sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd**** (used to install realmd)

and 

****realm join --user=kcmalinda-adm@kcmalinda.local kcmalinda.local**** (used to join the realm)


3. I was never able to install realmd on putty for some reason as it kept saying "access denied", but I tried to use mail01 machine to install and join the domain and it worked. 


[LAB-16](https://docs.google.com/document/d/1wuk_oRAItHPuvbSPUbo5ks1wP7xCvnrtY_CJBAa_m30/edit?usp=sharing)

