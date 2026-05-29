Start with the border router:


`interface g0/0`
`ip address 10.25.1.1 255.255.255.248`
`no shut down`

 
_Do this again with another IP:_


`interface g0/0`
`ip address 10.25.1.1 255.255.255.248`
`no shut down`


Same thing with East route to data center:

`interface g0/0`
`ip address 10.25.1.21 255.255.255.252`
`no shutdown`


Now West router: 

`interface g0/2`
`ip address 10.25.1.33 255.255.255.252`
`no shut down`

EAST ROUTER:

`interface g0/1`
`ip address 10.25.20.1 255.255.255.0`
`no shut down`

WEST ROUTER:

interface g0/0
ip address 10.25.1.34. 255.255.255.252
no shutdown

interface g0/1
ip address 10.25.40.1 255.255.255.0
no shutdown


CONFIGURE THE IP's for the PC's
