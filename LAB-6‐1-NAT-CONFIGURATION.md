### NAT CONFIGURATION ###

**Setting Interfaces**

ROUTER 1

Router>enable

Router#configure terminal

Router(config)#hostname R1

R1(config)#interface fastethernet 0/0

R1(config-if)#ip address <IP> <SUBNET>

R1(config-if)#no shutdown

R1(config-if)#exit

R1(config)#interface serial 0/0/0

R1(config-if)#ip address <IP> <SUBNET>

R1(config-if)#no shutdown

R1(config-if)#exit

ROUTER 2

Router>enable

Router#configure terminal

Router(config)#hostname R0

R0(config)#interface fastethernet 0/0

R0(config-if)#ip address <IP> <SUBNET>

R0(config-if)#no shutdown

R0(config-if)#exit

R0(config)#interface serial 0/0/0

R0(config-if)#ip address <IP> <SUBNET>

R0(config-if)#clock rate <>

R0(config-if)#bandwidth <>

R0(config-if)#no shutdown

R0(config-if)#exit

**Configure Routing**

Router 1

ip route <IP of other router FastEthernet> <SUBNET> <IP of other router Serial Port>

Router 2

ip route <IP of other router FastEthernet> <SUBNET> <IP of other router Serial Port>

**Defining Inside and Outside**


R1(config)#interface fastEthernet 0/0

R1(config-if)#ip nat inside

R1(config-if)#exit

R1(config)#interface serial 0/0/0

R1(config-if)#ip nat outside

R1(config-if)#exit

**Creating a Static Rule**

On Router 1

ip nat inside source static <First Available IP of Router 1> <NAT ADDRESS IP>