### DHCP ### 

Go into server -- Services -- DHCP -- Add Pool

Input Default Gateway, DNS Server, Starting IP, Subnet Mask, and Max Users

Pools must match VLAN subnets exactly, or you will get an APIPA address (169.254.x.x)

**MAKE SURE TO TOGGLE ON!**

The serverPool is the default pool for VLAN 1. 

**ip helper-address**

interface vlan x

ip helper-address 10.12.0.10

no shutdown -- VERY IMPORTANT

