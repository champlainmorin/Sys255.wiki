Setting up DHCP

The first command to start setting up DHCP is "sudo yum install dhcp". This downloads and installs DHCP for you. From there, open vim and open the file in the directory "/etc/dhcp/dhcpd.conf" as this is the config file for DHCP. Then below the commented area add the following lines of code:

subnet 10.0.5.0 netmask 255.255.255.0 {
option routers 10.0.5.2;
option subnet-mask 255.255.255.0;
option domain-name "zach.local"; # Or whatever the domain name is.
option domain-name-servers 10.0.5.5;
default-lease-time 3600;
max-lease-time 14400;
range 10.0.5.100 10.0.5.150;
}

Then make sure to write the buffer to the file in vim. Next, run the command "systemctl start dhcpd" and then "systemctl enable dhcpd". The first one starts the program, and the next one ensures it runs at start up. Then, run the command "firewall-cmd --add-service=dhcp --permanent" and "firewall-cmd --reload".

And there we go! For number five on the lab, here are three other items related to DHCP.