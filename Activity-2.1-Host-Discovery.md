Deliverable 8. Tech Journal - Reflections include trials, tribulations and commentary that will be useful to your future self:

I started with either doing a bunch of one-liners to get the results for each deliverable, but when I tried to write the bash code, alot of the time there was an error with the code, which was not resolved after rebooting and re-trying the run command a few times. So to resolve this issue I remote connected to the kali machine using Chrome Remote Connect, which allowed me to copy and paste the command directly into the terminal.

Specific example: 

1. Nmap -sn 10.0.5.2-50 > sweep3.txt → **“one liner”** 

The one liner above me saved the range of IP into the sweep3 text file, but gave me more information than I was required to get. 
What the output will look like (with the one-liner):

![{414ED56F-1D79-41D5-87B4-C0A953A7EC37}](https://github.com/user-attachments/assets/bbe1781a-223e-4ff4-a4e8-af8437e23a3a)


***


2. sudo nmap -sn 10.0.5.2-50 -oG - | awk '/Up$/{print $2}' >> sweep3.txt → **“run within a file”**

Instructions to run this command (with results, you can compare this to the previous command):

![{2629A36A-F517-49C5-81FB-06E0D05ECCB7}](https://github.com/user-attachments/assets/95ff536a-86ae-472f-a170-bd4861bea3dd)

***

Document:

https://docs.google.com/document/d/1o2GoSBkXzeFJZoHg0OTtWD_2CJ5DV713fVLUhrDlfy4/edit?usp=sharing


***
## Extras: 

Source: [Fping - A High Performance Ping Tool for Linux](https://www.tecmint.com/ping-multiple-linux-hosts-using-fping/)

Command: fping -g 192.168.1.0/24 
Cat sweep2.txt
Fping -s -g 10.0.5.2 10.0.5.50 -a 
(to get results for 10.0.5.2, use IP address: 10.0.5.1 as start IP)

Output: ![{F8E8B347-ED5F-4990-9428-EA0EBCACCEF7}](https://github.com/user-attachments/assets/f3087342-5b59-4fc2-ba5a-3e48e05f8a93)

(as you can see, I have used alot of one-liners to make it simpler for me, but my output is excessive, so I will try to incorporate more bash/bin scripts, so I can get the results I want faster and narrow down the information that I need). 

Alternative: 
![{056E4B2C-7042-4061-AD83-DA1A01A8EA0C}](https://github.com/user-attachments/assets/614098a3-8cf0-45b1-a12e-bfb56239f2ea)


***
## Ports and protocols:

![{FA9ECD75-83C6-4289-82F9-64D01778C083}](https://github.com/user-attachments/assets/c679180b-9c1e-48fe-9539-ca393f10a3d4)


