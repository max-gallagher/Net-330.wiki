# BGP

## Configuration/Commands

### Create Instance

- First you need to define the BGP router instance with `router bgp (AS num)`

### Identify Peers

- Second identify peers by setting their IP as a neighbor with `neighbor (peer IP) remote-as (peer AS)` _(for the peers IP use the IP of whatever interface is being used to connect to the router you are using)_

### Identify Networks

- Third you identify any external networks with `network (network address) mask (subnet mask)` 


## Command List/example format

`router bgp (AS num)`

`neighbor (peer IP) remote-as (peer AS)`

`network (network address) mask (subnet mask)`