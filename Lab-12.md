_****Mail Server Lab****_

In this lab, we set up the mail server. We set up an MX record, A record, and installed a POP3 server.

2.  The commands that were used in this lab are screenshotted and posted into the document below. I also have notes at the end of the document with the commands used and what they are used for. I will name a few: Grep -i pop /etc/services (used to find the exact port for the service, just change "pop" to another service), Ps -ef = prints all running processes, and Lsof -i (show all the network sockets) -n (shows ip addresses right away): lsof -i -n.

3. I did have trouble with nano, but it was resolved when I had the correct file.I also had to go into nmtui to properly configure the network since there was an issue there when trying to access my mail server on my wks01.


[LAB-12](https://docs.google.com/document/d/11MI4XY7uEAaoWnbXj56DloP_O_VgMKfnoL544Cby4Q8/edit?usp=sharing)