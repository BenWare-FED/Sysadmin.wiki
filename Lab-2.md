Cable ad01 to the lan

open server manager

edit ip address 10.0.5.5, netmask 255.255.255.0, gateway 10.0.5.2, DNS 10.0.5.2, make discoverable via lan

time should be UTC-5

device name is ad01-benjamin

restart the machine,

check connectivity

open server manager

select manage at the top right and select add roles and features

Select Active Directory Domain services and then add features, make sure active directory domain services is checked

restart destination server option and then yes

after install Promte the server to a domain controller

add a new forest and name it benjamin.local

Ignore the error

Ip address should now look like address 10.0.5.5, subnet 255.255.255.0, default 10.0.5.2, preferred 127.0.0.1

Go to DNS in server manager and the select AD01-benjamin and select DNS manager

go inot the forward lookup zone and right click benjamin.local and new host

enter fw01-benjamin as host and ip address is 10.0.5.2, make sure to select update associtated pointer PTR record, uncheck other option

Go to reverse lookup zone and right click then new zone

network id is 10.0.5

make new forward lookups for fw01-benjamin and ad01-benjamin

refresh view to make sure both zones have both addresses

Go to AD DS in server manager

right click ad01-benjamin and click Active Directory Users and Computers

under benjamin.local, right click the users menu and then new > user

user is benjamin.ware-adm and will be a domain admin

Full name is Benjamin Ware (adm), logon name is benjamin.ware-adm, uncheck password change requirement

Find the user and right click then select add to a group, write Domain Admins

Repeat for a non privileged account but dont add adm to the name and dont add them to any groups

Go to wks01-benjamin

set dns to 10.0.5.5

In control panel > system and security > system > computer name, make sure name is wks01-benjamin, and the domain is benjamin, enter the benjamin.ware-adm creds if asked.

Should get a welcome message

restart wks01

when signing into wks01 use benjamin.ware@benjamin and not the -adm account