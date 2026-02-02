### DHCP in Packet Tracer

**Creating Pools**

Create the pool : ip dhcp pool <Pool-Name>

Define Network and Subnet Mask : network <Net-IP> <Subnet-Mask>

Set the default gateway: default-router <IP>

Set DNS : dns-server <ip>

Set excluded-addresses range : ip dhcp excluded-address <IP> <IP>

**Working with serverPool**

Default DHCP Pool

Cannot be removed

**Assigning IP Helper-Address**

Entering the interface : interface Vlan<>

Setting IP that will help : ip helper-address <DHCP-IP>

**Issues**

To tell you the truth I had no major issues with this lab besides needing to look into ip helper-address a bit as I had never used it.