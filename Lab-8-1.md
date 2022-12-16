# OSPF 

## OSPF Configuration

### Prerequisite

- Enable and properly configure IP address for the port you are using

### Set up ospf instance

- Then run `router ospf (instance-id)` _(Generally you can just make the instance ID 1)_

### Set network address for the OSPF

- Then set up the network with `network (net-addr) (wildcard-mask) area (area-number)` _(The wildcard mask is what you get when you subtract each of the 4 sections of a subnet by 255) _ 

Link to a subnet/wildcard [Cheat Sheet](https://nsrc.org/workshops/2009/summer/presentations/day3/subnetting.pdf)

- Repeat on the next router until this has been done on all routers being used

## Example from lab 8-1

`enable`

`config t`

`hostname Max-Border-Router1`

`interface GigabitEthernet 0/0`

`no shutdown`

`ip address 10.3.1.1 255.255.255.248`

`exit`

`router ospf 1`

`network 10.3.1.0 0.0.0.7 area 0`

## Command List

`router ospf (instance-id)`

`network (net-addr) (wildcard-mask) area (area-number)`