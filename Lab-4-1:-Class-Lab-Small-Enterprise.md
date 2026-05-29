This is going to be the alternative lab!

<img width="918" height="482" alt="image" src="https://github.com/user-attachments/assets/ef61605a-3997-429f-a0ac-4c12140671ea" />

(here is the set up without the cables/connectors):

1. We will start configuring the multi-layer switches:

Go to the command terminal in your multi-layer switch --> (WEST-MLS) and repeat this three times

`enable`

`configure terminal`

`hostname WEST-MLS`
`ip routing`

**Create the VLANs:**

`vlan 100`
`name west-clinic`

`vlan 110 `
`name west-admin`

** The next step is to create VLAN interfaces: **

`interface vlan 100`
`ip address 192.168.10.1 255.255.255.0`
`no shutdown`
`exit`

`interface vlan 110`
`ip address 192.168.11.1 255.255.255.0`
`no shut down`
`exit`


Now you will repeat this for your two other MLS.


***


Now it is time to configure Trunk Ports (WEST MLS --> repeat for two other MLS's):

<img width="406" height="45" alt="image" src="https://github.com/user-attachments/assets/e03002c2-8610-4546-821c-e6cf7f94c20d" />
<img width="431" height="65" alt="image" src="https://github.com/user-attachments/assets/3b24fac0-2f3b-4419-ab42-3b32494e078c" />

**Make sure we are also configuring the north switch: using
`hostname North-West-Wing switch`

***


Configuring access ports and VLANS:

<img width="404" height="181" alt="image" src="https://github.com/user-attachments/assets/1233c7e6-cc99-4291-b688-f1a39552e345" />


***
On CLI on **South-west** and **North-west** switches configure trunk ports to MLS:

`interface fa0/1` (as North-SW)
`interface fa0/2` (as South-SW) 

`switchport mode-trunk`
`no shutdown`

SAVE:

end
copy-running-config startup-config

Repeat this for the South switch!

***
Finally, you will connect the cables using straight-through for the PC's to the MLS and configure the PC IP address to test connectivity. 

***


Extra note: deleting a VLAN (if I make a mistake): 

`enable`
`configure terminal`
`no vlan 100`




