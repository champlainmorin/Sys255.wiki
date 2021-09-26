Setting up DHCP

The first command to start setting up DHCP is "sudo yum install dhcp". This downloads and installs DHCP for you. From there, open vim and open the file in the directory "/etc/dhcp/dhcpd.conf" as this is the config file for DHCP. Then below the commented area add the following lines of code:

subnet 10.0.5.0 netmask 255.255.255.0 {
option routers 10.0.5.2;
option subnet-mask 255.255.255.0;
option domain-name "zach.local";
option domain-name-servers 10.0.5.5;
default-lease-time 3600;
max-lease-time 14400;
range 10.0.5.100 10.0.5.150;
}

Then make sure to write the buffer to the file in vim. Next, run the command "systemctl start dhcpd" and then "systemctl enable dhcpd". The first one starts the program, and the next one ensures it runs at start up. Then, run the command "firewall-cmd --add-service=dhcp --permanent" and "firewall-cmd --reload".

And there we go! For number five on the lab, here are three other items related to DHCP. The first thing is the discovery request, whereupon a computer without an address sends out a request for an IP address. The command on Windows for simulating this is "ipconfig /renew" after doing the command "ipconfig /release", as this gets rid of the current IP by releasing it and then renews it by contacting the server for a new IP address. After this, there is an offer packet, which the server sends to the computer with an IP address offer. From there is a request packet that the computer then broadcasts to the DHCP server for the IP that was offered. Finally, and a fourth thing, is that there is an ACK or acknowledgement from the server that the IP is given to the computer to use for either an unlimited or limited amount of time, depending on leasing.