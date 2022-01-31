Lab00 - Routing and Windows:

Using the skills from the previous class System Administration 1 and Network protocols, I built a network that will be used for future labs. 

Goal(s): 

- Build a realistic server environment consisting of routed network LAN and WAN and introduce Server 2019 Desktop and Core and the system required to manage them.


2. Control C to complete/stop ping on FW01 machine, sconfig for AD01 for network settings, Test-NetConnection champlain.edu -TracerRoute -Hops 3 (CHECKING THE FIRST THREE HOPS OF MY ROUTE), GET-DnsServerResourceRecord -ZoneName kc.local -ComputerName ad01-kc RRType A (PRINT OUT DNS RECORDS), GET-DnsServerResourceRecord -ZoneName 5.0.10.in-addr.arpa -ComputerName ad01-kc RRType ptr (PRINTS OUT PTR RECORDS, THE ZONE NAME IS FROM THE DNS MANAGER, shown in figure 1.0): | There are also more commands that were specifically mentioned and highlighted in green on the document below. 


_figure 1.0_ --> Figure it **NOT** displaying, so it will be at the bottom of the lab document in the link below. 

3. Overall the lab went pretty okay, but I did have issues with the Local account and Domain account in AD. Local accounts can only access resources on the local OS itself and **NOT** the AD. AD creds (in the AD on the DC) can access resources across the entire AD. I also had issues and I believe still currently having issues with downloading items on the Add Roles and Features Wizard as they are still stuck on the same installing spot. I've already tried to reverse the download to restart, but it is doing the same. I will try again to see if it will work. The screenshot is at the bottom of the document down below (_figure 1.1_). 

4. All additional information will be noted in the lab document here: 

[LAB00 DOCUMENT](https://docs.google.com/document/d/1kPoEp3FCP2PlPl5Dbhh0Q3dwkMAN12CfkfVYfF3FfQI/edit?usp=sharing)


