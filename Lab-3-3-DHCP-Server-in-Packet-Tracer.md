- After enabling the DHCP server on the server we created in the previous lab, we create server pools for each department

(insert image)

- Now we are going to test the DHCP Server
Goal: the new workstation should be able to get an ip address from the DHCP servers

To test this:

Go to East-Core on the switch and go to the command line:

`enable`
`configure terminal`

`interface fastethernet 0/4`
`switchport mode access`
`switchport access vlan 1`
`no shutdown`
`exit`

Now we have to click the PC to enable/use DHCP 
At this point, we will do another verification and go to the command prompt and use the command: `ipconfig` You should be able to see the VLAN pool 1!! YAY



