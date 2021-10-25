Setting up Static IP and Connecting to DC

I used the command “nmtui” to open the tool to set up the IP address. From there, I go to “Edit connection…” and after that, I set IPv4 configuration to manual and input the address I want, in this case “10.0.5.3” and there we go. Static IP set. I then set my gateway to 10.0.5.2, and my DNS server to 10.0.5.5. Search domains is then set to "zach.local". Then it is all set, all that is left to do is create a pointer to it in the DNS record of the active directory.

Adding a User

To add a user, simply use the command "sudo useradd [USERNAME]" to add the user. To give that user a password, type "sudo passwd [USERNAME]". To make an admin user, type "useradd -aG wheel [USERNAME]" instead of "sudo useradd [USERNAME]" when first making the user. Then do the password thing as usual. To add a user to an existing group, use the command "usermod -a -G [GROUPNAME] [USERNAME]".

Secure Shelling into DHCP01

From your workstation, open Powershell. Then, type "ssh zach@dhcp01-zach" and then confirm the connection by typing "yes". It will then ask you for the user's (zach's in this case) password. After typing it in correctly, the Powershell window will display the bash command prompt of the DHCP system in the zach account. 