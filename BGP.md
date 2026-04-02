# BGP

Key Terms:

AS(Autonomous System) - A network under one organization's control that holds a unique AS number.

Neighbor - A router that you are configuring BGP to talk to.

Prefix - The network route being advertised.

**Step 1**

router bgp [AS-number]

Enters BGP configuration mode

**Step 2**

neighbor [neighbor ip] remote-as [neighbor AS number]

Manually telling router who to communicate with and where they are (AS number)

**Step 3** network [network address] mask [subnet-mask]

Advertising your own networks not looking for others.

**Step 4**

router bgp [AS number]

redistribute ospf 1

This allows all learned ospf routes to be advertised.

**Step 5**

ip route 0.0.0.0 0.0.0.0 [ISP-IP]

Creates default route pointing to ISP

default-information originate

Tells ospf to share with internal routers.

**Troubleshooting and Testing**

show ip bgp summary

show ip bgp

show ip interface brief

show ip ospf neighbor

