Cable firewall with net0 to wan and net1 to lan, not the mac addresses

In firewall press 1 and follow instructions

On main screen press 2, select wan, no dhcp, /24(255.255.255.0), upstream is 10.0.17.2, IPv4 name server = 10.0.17.2, no ipv6 or dhcp, <enter> to bypass ipv6, no dhcp, no http for gui

2 again, lan, no dhcp, 10.0.5.2, /24(255.255.255.0), gateway <enter> to bypass, no dhcpv6, bypass ipv6 with <enter>, no lan dchp, no http revert

Cable the windows machine to lan

name the machine wks01-benjamin

make a new local admin

open account system settings

add new local user with the username benjamin.ware-loc, make sure password never expires

Add to the administrators group

logout of champuser and in with new local admin

change ip address to 10.0.5.100, subnet 255.255.255.0, default gateway 10.0.5.2, preferred DNS 10.0.5.2

Open pfsense by typing 10.0.5.2, sign in

use the wizard, override DNS server on ppp/wan

hostname: fw1-benjamin

domain: benjamin-local

primary dns 8.8.8.8

rfc1918 networks: uncheck "Block private networks from entering via WAN"

