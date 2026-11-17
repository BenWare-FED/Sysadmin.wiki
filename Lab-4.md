On ad01 find Internet Explorer enhanced security configuration and disable it for admins

ssh from ad01 to the linux machine using ssh benjamin@10.0.5.3

while sshed, type: 

sudo dnf install -y dhcp-server

cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak

vim /etc/dhcp/dhcpd.conf

stuff added to dhcpd.conf is 

subnet 10.0.5.0 netmask 255.255.255.0 {

<tab> option routers 10.0.5.2;

<tab> option subnet-mask 255.255.255.0;

<tab> option domain-name "benjamin.local";

<tab> option domain-name-servers 10.0.5.5;

<tab> option range 10.0.5.101 10.0.5.125;

;

type : to open vim command line and then type wq

type systemctl start dhcpd

type systemctl enable dhcpd

type firewall-cmd --list-all

firewall-cmd --add-service=dhcp --permanent

firewall-cmd --reload

firewall-cmd --listall

go to windows machine 

change ip and dns stuff to automatic