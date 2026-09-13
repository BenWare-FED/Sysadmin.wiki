SSH Research:

Allows for remote connections via commandline/terminal

Typically uses port 22

Lab work:

Bridge of DHCP01 set to SYS01034 which is my LAN, model is Intel E1000, MAC is BC:24:11:3F:9C:9E.

Account on rocky vm is champuser

using nmtui

Connect is named Wired connection 1, changed the name to ens18

I was able to edit all the network stuff just fine but I can't change the hostname because I do not have sufficient privileges.

My ifconfig isn't working. It says that the command isn't found. The command "ip a" worked.

NOTE: In order to become a root user sign into champuser and then type "sudo -i"

Hostname has been changed

New and useful commands:

wget: downloading files over http.

tcpdump: capture and analyze network packets. Kinda sounds like wireshark lite.

iptables: configuring firewall rules. Could be useful for troubleshooting problems if they ever come up.


A and PTR added for dhcp01-benjamin to the DNS. Test time
User benjamin has been added with the current default password

Success in all parts of user creation.

Both pinging inside and outside the network was successful