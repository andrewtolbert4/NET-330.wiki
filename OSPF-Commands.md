# OSPF COMMANDS #

**Configuring Interface IP Addresses**

enable

configure terminal

hostname [RouterName]


interface [interface-type] [interface-number]

ip address [IP-address] [subnet-mask]

no shutdown

exit

**Enabling OSPF**

router ospf 1

**Advertising Networks**

network 10.1.1.0 0.0.0.3 area 0

network 10.1.20.0 0.0.0.255 area 0

write memory

**Verification**

show ip ospf neighbors

show ip route

show ip protocols

show ip ospf interface

show ip ospf database




