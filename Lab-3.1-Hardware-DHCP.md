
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


