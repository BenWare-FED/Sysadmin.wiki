First going to try using powershell and ssh

Successful login

I think I successfully saved the changes using the command wq in vim.

Path to changing from static to dynamic is settings > Network & Internet > Ethernet > benjamin.local > IP settings

To edit the lease time of ip addresses given by dhcp, add default-lease-time and/or max-lease-time to the bottom of the config file under the range. Time is measured in seconds. [Reference](https://linux.die.net/man/8/dhcpd).

Make sure to restart the service with systemctl restart [service] in order to have any changes made to configuration files be applied

To get a new dhcp lease on windows use "ipconfig /release" then "ipconfig /renew"