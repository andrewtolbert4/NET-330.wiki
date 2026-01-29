### LAB 3.1

sudo apt update 

If time discrepency

sudo timedatectl set-ntp true

On Skiff Server (Kali) - configure the DHCP server

edit /etc/default/isc-dhcp-server

update line to INTERFACESv4="eth0"

edit /etc/dhcp/dhcpd.conf

add the following subnet definitions to the bottom of the file

subnet 192.168.1.0 netmask 255.255.255.0 {

range 192.168.1.200 192.168.1.205;

option routers 192.168.1.1;

}

subnet 192.168.3.0 netmask 255.255.255.0 {

range 192.168.3.200 192.168.3.205;

option routers 192.168.3.1;

}

sudo systemctl start isc-dhcp-server   Should be Active

**Troubleshooting** 

Skiff was connected to internet not router

Ensure interfaces are configure with proper subnet

IP Helper configuration was set to wrong interface

Permanent Configuration for DHCP

Fix Time Discrepancy

**Commands Used in troubleshooting:**

Router> enable 

Router# configure terminal

Router(config)# interface FastEthernet 0/X

Router(config-if)# ip helper-address 10.1.1.50  ! IP of the DHCP server

Router(config-if)# exit

Edit /etc/NetworkManager/NetworkManager.conf and set managed=true.

sudo systemctl restart NetworkManager


