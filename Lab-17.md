_****Week 9 - TCP/UDP Analysis****_

In this lab, I observed network traffic capture. I specifically looked into NTP (Network Time Protocol), UDP (User Datagram Protocol), and TCP (Transmission Control Protocol), and three-way handshake: SYN (client communicates with the server), SYN-ACK (Sever acknowledges the client request and responds), ACK (final part of the handshake, the client acknowledges the response of the server and then sending of data can start. TCP goes back and forth acknowledging every single packet. 


****UDP  = user data protocol****

Connectionless protocol (stateless) wouldn’t know I was received
Faster than TCP

****TCP = Transmission control protocol****

connection-oriented  (stateful)
TCP slower (milliseconds) than UDP
TCP is powerful, re-arrange the order of packets that are not in order sequence numbers re-acknowledgment and re-transmission
three-way handshake


2.  No commands were used, but the filter bar in Wireshark was used. 

3. I needed to run a ipconfig /flushdns on cmd prompt because when I stopped the capture on Wireshark, I never had the "FIN" at the bottom of the capture, which indicated I did not close out of http://testmyids.ca/ before I stopped the capture.


[LAB-17](https://docs.google.com/document/d/1adFq-nbI-pYnflDvzwyxEAUmSdjdyffhIgcS4Aog4qw/edit?usp=sharing)

