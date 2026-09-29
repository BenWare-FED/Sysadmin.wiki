Cable the linux machine to lan

login as root

follow the manual that you already made for making an ip address in linux

extra ip info: address 10.0.5.3/24,  gateway 10.0.5.2, dns 10.0.5.5, search domain is benjamin.local, hostname is dhcp01-benjamin

after configuring the ip stuff, in the command line type systemctl restart network

make a new admin user using 

adduser benjamin 

passwd benjamin

usermod -aG wheel benjamin

Add this machine to the dns in ad01 