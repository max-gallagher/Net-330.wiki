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

-Copy to south core switch

### Configure North Wing Edge Switch

-Assign ports to each vlan

(in the context of the lab it is 6 ports to clinic, 4 ports to visitor, and 6 ports to office)

### Configure Data-Center-Core Switch

-Connect to the router (remember no trunk)

### Configure DHCP Server 

-Assign DHCP ip address and default gateway

-Create a DHCP pool for each VLAN and turn DHCP service on

-Connect to Data Center Core switch

_If any issues come up try checking lab 3-3 for instructions_

### Config DNS

-Assign ip to DNS Server

-Connect to Data Center Core 

-Enable DNS

-Create a servers by tunning the `ns.station-number-word.com Address: xxx.xxx.xxx.xxx` and `dhcp.station-number-word.com Address: xxx.xxx.xxx.xxx` commands

## Issues Encountered

-When configuring data-center-core switch I accidentally connected through a trunk port
-Messed up when routing ips
-Messed up in initial DHCP config due to default gateway