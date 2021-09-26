Setting up DHCP

The first command to start setting up DHCP is "sudo yum install dhcp". This downloads and installs DHCP for you. From there, open vim and open the file in the directory "/etc/dhcp/dhcpd.conf" as this is the config file for DHCP. Then below the commented area add the following lines of code:
`
subnet 10.0.5.0 netmask 255.255.255.0 {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;option routers 10.0.5.2;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;option subnet-mask 255.255.255.0;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;option domain-name "zach.local"; # Or whatever the domain name is.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;option domain-name-servers 10.0.5.5;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;default-lease-time 3600;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;max-lease-time 14400;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;range 10.0.5.100 10.0.5.150;
}
`
Then make sure to write the buffer to the file in vim. 