### Configuring PAT ###

**FOLLOW LAB 6-1 TO CONFIGURE ROUTER INTERFACES AND INSIDE AND OUTSIDE INTERFACES**

Creating and Address Pool name "test" for the PUBLIC IP ADDRESSES

ip nat pool test <ip> <ip> netmask <subnet>

Create an Access-List that defines which internal IPs can use the PUBLIC IP ADDRESS pool test.

access-list 1 permit <R1 NET-ID IP> <Reverse Serial SUBNET>

Assign pool and access rule to interface with nat statement.

ip nat inside source list 1 pool test overload

Should be then able to connect from pcs to router0

**Command to show IP NAT TABLE**

show ip nat translations

