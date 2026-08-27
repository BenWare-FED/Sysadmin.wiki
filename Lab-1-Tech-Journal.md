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