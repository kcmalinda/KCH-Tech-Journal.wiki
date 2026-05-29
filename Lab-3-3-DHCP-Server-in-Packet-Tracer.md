- After enabling the DHCP server on the server we created in the previous lab, we create server pools for each department

<img width="639" height="562" alt="image" src="https://github.com/user-attachments/assets/d2666265-d5c4-46bc-b611-99929c2fc83f" />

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


<img width="524" height="496" alt="image" src="https://github.com/user-attachments/assets/e030a5e5-449b-4e98-b499-7abd218966c9" />

Now we have to configure DHCP relay --> we repeat this process for each user VLAN:

**Commands done in East Core Switch:**

`enable`
`configure terminal`

`interface vlan 100` --> change this base on each VLAN #
`ip address 10.25.11.1 255.255.255.0`
`ip helper-address 10.25.10.2`
`no shutdown`

10.25.11.1 = gateway for Facstaff (changes)
10.25.10.2 = DHCP server on VLAN 1 (this stays the same)






