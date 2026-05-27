Server IP based on Lab 2-1:

IP: 10.25.10.2
Subnet mask: 255.255.255.0
Default gateway: 10.25.10.1

After configuring the IP addresses, go to East-Core-Switch (in the CLI tab) and put this in the command prompt to configure switch:


`enable`
`configure terminal`

`interface fastethernet 0/3`
`switchport mode access`
`switchport access vlan 1`
`no shutdown`
`exit`

`interface vlan 1 `
`ip address 10.25.10.1 255.255.255.0`
`no shutdown` --> this is because the VLAN 1 interface is disabled (or shut down by default) 
`exit`

`end`

`copy running-config startup-config`

## after this prompt, you can just click enter

After this, we will connect generic server0 to Eastcoreswitch0 using a copper straight-through and ping the ip address on Sever0. 
 
