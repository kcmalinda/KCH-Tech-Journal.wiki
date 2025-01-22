Link to document: [Lab 1.1 | Routing and DMZ](https://docs.google.com/document/d/193ZjyiKd8mYC6Wqv9J1NeZeKl1AOQ3PCtP7cZ33MLaA/edit?tab=t.0)


In this lab, we configured these virtual machines: RW "a computer that sits outside your organizations network, FW "vyos firewall that connects SEC-350 (ISP), DMZ, and LAN Networks, Web01 which is the organizations CENTOS web server **in the DMZ**, Log01 which is the organization's CentOS log server (in DMZ for now)

***

# _RW01:_ [SEC350-WAN]
1. Add sudo user: **sudo adduser kc**
![{F92A078F-15AB-47F4-B68D-786370B317BC}](https://github.com/user-attachments/assets/056a4bc5-6163-4fe6-a0f8-cd9f989d4218)
**sudo usermod -aG sudo kc** < to upgrade user
hostname: **hostnamectl set-hostname rw01-kc**
**ip a** to see ip address

2. Configure IP configuration (ip, mask, gateway etc.)
![{4997595A-0833-4C9B-8030-72C1B3D746E0}](https://github.com/user-attachments/assets/61f71032-0621-4e02-bc17-777cc0c51cd3)

3. Configure IP route to direct certain traffic to the organization’s DMZ

![{C31AC7D0-D4E4-45A6-A1E2-239DF03EAB1B}](https://github.com/user-attachments/assets/be2c108a-bfeb-4b00-be03-36fb5a07fce4)


Note: change champuser password for extra security using _passwd_



***
# _FW01:_

1. Add and set adapters in VSphere
Purpose: join fw01 three network's interfaces to the appropriate networks and provide routing and NAT service to clients residing on those networks
![{ABE28D5D-0BF2-4F5B-8486-7F25A47116FF}](https://github.com/user-attachments/assets/c72879ad-566f-44c8-b77e-e042ffcc9e9c)

![{16B96B4F-BDC6-47A5-80E9-C872B4B0B877}](https://github.com/user-attachments/assets/7543eb01-0690-4136-87de-da77bb374a9e)
 I had to add

2. Configure hostname

![{68B72D98-4764-404D-8C2F-DB071FEBAFD4}](https://github.com/user-attachments/assets/6b4f8d21-37c1-4924-a053-eed841f9900c)
Continue to click exit a few times until login prompt. 

3. Configure ip address configuration per the 3 interfaces

Adding an interface manually on vyos because we need 4 interfaces total:
![{B51D636F-009C-466B-AFC0-B57AD63C2623}](https://github.com/user-attachments/assets/5bee0afd-5169-4bf8-b928-d07e22b9a765)

What **"show interfaces"** command should display:
![{117FB09A-6E11-4277-B54E-32414CB756D4}](https://github.com/user-attachments/assets/7edecfce-83e9-4b95-a2c7-fabc8cde1cc3)
Configure
set interfaces ethernet eth0 description SEC350-WAN
commit
save
exit

**show interfaces**  is used to give a description of the interfaces --> copy step 3 (making sure the description match)
***

set interfaces ethernet ethX address IPADDRESS/MASK

'ethX being the interface'

output should look like this:
![{6FD76B39-2226-4D7D-92C3-69627F0593E3}](https://github.com/user-attachments/assets/c0c9a89b-874d-4a13-9f39-45b52a4e2ceb)
4. Set default routing rules
5. Set DNS forwarding and forwarding rules
![{C512CF84-0720-4F83-8715-DAC59D7AF69E}](https://github.com/user-attachments/assets/fd991ece-70cb-48f5-854e-49785dc7c95b)

configure
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit -> save -> exit
ping google.com - RUN AS TEST
6. Set NAT rules



The SEC350-WAN interface on fw01 needs to be informed on how to get out to the internet.  We will set both the default gateway and DNS server to the SEC350-Gateway Firewall at 10.0.17.2.
![{9D34AA02-FAC9-4FBF-BE6D-8D5B3782AB26}](https://github.com/user-attachments/assets/716f99dd-61b9-484d-b410-3222df94174a)

Ping google: **ping -c1 google.com**

# _Web01:_

![{FB22F1E7-B309-4444-88FF-F967A82FC596}](https://github.com/user-attachments/assets/3307e0ba-63b7-41fd-b256-5055f7d48ad6)

1. Add user, set password, add to sudo (wheel) group
**nmtui** can be used for quick and easy configuration
![{D8F39B6E-22C9-4160-8A7F-D93B4579AD72}](https://github.com/user-attachments/assets/c988eff4-33c5-4988-aa89-fb170d3fad05)

2. Set hostname: **hostnamectl web01-kc**
3. Set ip configuration (static) including Gateway and DNS
4. Set firewall rules **and ** Configure as a web server
![{07AD3182-AF69-4B04-9019-83B9E11CC8FE}](https://github.com/user-attachments/assets/6cb1fa98-9ab6-4a1b-b9a1-d0f2d5a9cbe5)

6. Configure as rsyslog client
![{C3F24417-3616-45D7-9CB6-4F695B8B16DD}](https://github.com/user-attachments/assets/05778875-c171-4895-8d6b-a915f0a820cb)


On web01, use the local logger utility to send a syslog message: sudo systemctl restart rsyslog
logger -t test TESTFROMWEB01TOLOG01

on Log01: **sudo tail /var/log/messages**
and that is when you will receive the test message from web01



***

# _Log01:_

![{D9DB4936-46F5-475A-888D-E6A4F7E3E7D9}](https://github.com/user-attachments/assets/c373294a-4f24-4436-8182-fadb12286e37)

1. Add user, set password, add to sudo (wheel) group
2. Set hostname
3. Set ip configuration (static) including Gateway and DNS
4. Set firewall rules
5. Configure as rsyslog server
![{E2AB501A-5A7F-491E-B61A-AD793550D387}](https://github.com/user-attachments/assets/e193af66-baec-49e8-81b0-279e9c696465)


You can check to see if rsyslog is listening appropriately to these ports:
![{531C1A71-37C5-45A9-A6A8-E42D78F29D94}](https://github.com/user-attachments/assets/28a7786a-7a8c-4e51-9a02-31aeeb9a305d)

***

## Extra:
![{7F8E614D-C47B-40BA-AC4C-FEB75E2D5F78}](https://github.com/user-attachments/assets/ca201efb-954f-437e-8bc3-05142a1c8d57)

Rw0 1->SSH->web01->SSH->log01
From rw01, use a SSH session to login to web01, from that SSH session login to log01.

## Testing:
![{F3DB5F31-8C18-4879-8427-8A3D3BDDB362}](https://github.com/user-attachments/assets/e759fcd8-633a-46de-8750-daadf0a7c423)

