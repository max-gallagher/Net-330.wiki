## Design 

### Creating your subnet table

-Keep in mind how many vlans you are going to be using

-Try to order by the size of each subnet to stop the table from getting too complicated

-In the instance of lab 4-2 we used the subnet of 10.4.0.0/8

-With 4 vlans 

Clinic: 300 ips

Visitor: 300 ips

Office: 3800 ips

Counseling: 150 ips

### Network Design

-Create Distribution, Core, and Edge boundaries

-Edge Switches will be north wing, south wing, and counseling center 

` Use 2960 switches `

-Core Switches will be North-Core, South-Core, and Data-Center-Core

` Use 2960 switches `

- For DNS and DHCP add 2 servers

- Add Hospital Router in the Distribution Layer

` Use 3560 Multilayer Switch `

## Build

### Multilayer Switch (Distribution/Border Layer)

-Enable Routing

`ip routing`

-Add vlans

`interface vlan x` (x = vlan number)

-Configure ips for each vlan (this is after running the interface command for the specific vlan)

`ip address xxx.xxx.xxx.xxx 255.255.255.0`

-Run `no shutdown`

-Configure trunk ports

### Configure North Core Switch

-Add vlans

`switchport access vlan x` (x = vlan number)

-Configure trunk ports to connect to router and edge switch
