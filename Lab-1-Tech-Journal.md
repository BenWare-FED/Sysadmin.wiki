All vms have a snapshot

net0 network adapter for fw01 vm is set to SYS01013 which is the WAN, model is Intel E1000, MAC address is BC:24:11:E7:03:19.

net1 network adapter for fw01 vm is set to SYS01034 which is the LAN, model is Intel E1000, MAC address is BC:24:11:8D:06:FB.

Not setting up VLANS

WAN interface name entered as em0 and LAN entered as em1. Auto detect did not work, have yet to arrive at the menu shown in the instructions.

Arrived. my interfaces are labeled as em0 and em1 instead of vtnet0 and vtnet1 but everything else looks the same.

Success.

webConfigurator URL is https://10.0.5.2/

wks01 net0 bridge set to SYS01034, model is Intel E1000, MAC address is BC:24:11:F6:D3:7B

admin passwork on windows machine is Ch@mpl@1n!26. Just a note, my windows machine did not come with a default champlain user and I only have admin and deployer but I dont think that matters as we are only using the admin account anyways.

New problem, I only have an Ethernet network connection and it is not connecting to the internet and I dont know how to configure it.

I think I figured it out, the configuration menu in settings > Ethernet > click the network > then edit the ip assignment

Restarting the machine to see if everything stays and works properly.

Everything appears to now be on track.

Left pfsense password as default

Ping test successful kinda. It only works after I ping google first.

I think I have a DNS problem as my windows machine still isn't connected to the internet and not all the dns stuff is showing up with ipconfig /all in the windows vm

Double checking pfsense webpage. Hit finish on the wizard and now my firewall will work immediately for pinging champlain.edu but dns stuff is still missing for windows.

Added the upstream gatway ip to the static ip config section in the pfsense wizard in the wan section. Didn't fix the problem. It appears that I also can no longer ping champlain.edu from my fire so Im undoing what I did. Its gone anyway so who knows if it would have fixed my problem.

My firewall still says champlain.edu is a unknown host

Redid the interface ip address setup for the WAN

pinging from the firewall console is working again.

lets try setting up a local admin and see if anything changes.

Password is the same as the other admin account

Apparently all I need to do to connect my windows vm to the internet was to ping 8.8.8.8 for the standard four time during which the first two pings timed out but the other two made it. But it cant ping websites by name.

Just tried pinging 8.8.8.8 again and all packets were lost because all four timed out. Im pretty sure everything is a DNS problem.

After watching the DNS video for this weeks reading, I believe that my problem is my Resolver is not doing its job. In pfsense in the DNS Resolver settings Im going to turn on DNS Query Forwarding and see if that fixes the problem.

Pinging 8.8.8.8 still works, Still getting the message that ping request could not find host google.com

In the DNS Server Settings in the General setup section of pfsense, allow DNS server list to be overridden by DHCP/PPP on WAN or remote OpenVPN server is turned on so Im going to turn that off an see what happens.

Pinging 8.8.8.8 still works, pinging google works now too, so does pinging champlain.edu and FBI.gov

I closed my powershell and reopened it to get a clean window and now no ping attempts work on any target

I just checked the pfsense DNS Resolver menu and I had to approve some changes, everything is working again.

I closed and opened powershell it stopped working again.

So pinging is working again after I opened a tab in Microsoft Edge and searched champlain.edu which worked and the pings worked after that.

I have encountered no further problems and everything seems to be working finally.



