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


Now it is time to configure Trunk Ports:





***


Extra note: deleting a vlan (if i make a mistake): 

`enable`
`configure terminal`
`no vlan 100`




