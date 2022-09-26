# Server Pools



## Creating Server Pools

1. Open DHCP Server

2. Assign IP and Default Gateway

3. Go to services tab and click DHCP

4. Turn on DHCP

5. Create a server pool for desired VLAN

6. Set default gateway to that of desired VLAN

7. Set start ip address to something within that vlan (recommended 20, 50, or 100)

8. Set maximum users as close to requirement from subnet table as possible.

9. If DNS is set up set DNS server to the ip of your DNS Server

## Assigning IP helper addresses 

1. Open your main rounter

2. Go to CLI and follow this code format

``
`enable`

`config t`

`interface vlan (desired vlan #)`

`ip helper-address (DHCP Server IP)`

``


