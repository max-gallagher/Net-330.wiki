# OSPF 

## OSPF Configuration

- Enable and properly configure IP address for the port you are using

- Then run `router ospf (instance-id)` _(Generally you can just make the instance ID 1)_

- Then set up the network with `network (net-addr) (wildcard-mask) area (area-number)` _(The wildcard mask is what you get when you subtract each of the 4 sections of a subnet by 255) _ 

Link to a subnet/wildcard [Cheat Sheet](https://nsrc.org/workshops/2009/summer/presentations/day3/subnetting.pdf)

- Repeat on the next router until this has been done on all routers being used

## OSPF Authentication

