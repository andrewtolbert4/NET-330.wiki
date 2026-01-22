**Important Commands** 

configure terminal - Gets you to config

interface x - allows you to edit a certain ports interface

**Edge Configuration**

interface range FastEthernet 0/x-y - Allows you to configure multiple ports at once

switchport access vlan x - Defines the vlan for all ports in the previously set range

**Routing**

ip routing - Enables multilayer switch

interface vlanx - Brings you to certain vlan configuration mode

ip address x.x.x.x x.x.x.x - sets the ip address to the previously stated vlan (This is the default gateway for the machines)

**Trunk and Access**

switchport mode trunk/access - Allows you to change the switches mode to trunk or access

switchport access vlan x - Gives trunk access for set vlans

switchport trunk allowed vlan remove x - Takes trunk access for prompted vlans

**VLAN creation**

vlan x # - creates the vlan and gives it a number

vlan x - Gives the vlan a name once in vlan configuration

exit

write memory - saves

