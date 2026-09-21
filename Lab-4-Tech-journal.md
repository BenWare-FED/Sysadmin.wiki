First going to try using powershell and ssh

Successful login

I think I successfully saved the changes using the command wq in vim.

Path to changing from static to dynamic is settings > Network & Internet > Ethernet > benjamin.local > IP settings

To edit the lease time of ip addresses given by dhcp, add default-lease-time and/or max-lease-time to the bottom of the config file under the range. Time is measured in seconds. [Reference](https://linux.die.net/man/8/dhcpd).

Make sure to restart the service with systemctl restart [service] in order to have any changes made to configuration files be applied

To get a new dhcp lease on windows use "ipconfig /release" then "ipconfig /renew"

Related items in wireshark:

1) DNS activity: Once the command to release the current ip address lease was given on the windows machine, It immediately reached out the the dns server and was querying about its SOA (state of authority).

2) MDNS queries with the "QM" question happen both between the ip address release and dhcp activation and after the dhcp dora. The first one use the mac address of the windows machine while the second one uses the assigned ip address.

3)After the dhcp was activated and the windows workstation gained its ip address, there wree multiple ARPs for the windows machine figuring out the structure of the network such as its own ip address and the ip address of the default gateway.