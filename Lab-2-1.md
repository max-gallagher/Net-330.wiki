## Navigation Commands

`enable` this will enter you into enable mode which is needed for most commands

`config t` brings you into the configuration terminal

`show run` shows running commands 

## VLAN Creation

`vlan x` creates vlan where x = vlan number

`name y` names the vlan where y = vlan name


## Setting access and trunk ports on switch

`interface range FastEthernet 0/x-y` lets you select what ports you want to configure

`switchport access vlan x` switches the vlan of all selected ports

`switch port trunk vlan x` switches 

## Configure Interface Ranges

`interface range FastEthernet 0/x-y`