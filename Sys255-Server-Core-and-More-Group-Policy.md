# Getting Started with Windows Server Core

All Windows Server Core is a basic command line only interface version of Windows Server. To start setting up the hostname, domain, and IPs of the server, use the command "sconfig". This is a wonderful command that lets you set up all of the network settings and is a place where you can join the domain that you want. All you have to do is give the name of the domain and then log in with a domain admin account, much like any other Windows environment joining a domain. 

Remote Server Administration Tools (RSAT) Setup

Now back on AD, go to Add Roles and Features, and then get down to the Features section. From there, check Remote Administration Tools, and then check "AD DS and AD LDS Tools", and go down that subtree, and check "File Services Tools" and in THAT subtree, check "File Server Resource Manager Tools". Then finish the installation of these features. Then go to the Server Manager main screen, right click on "All Servers" and click "Add Servers". Then find the FS01 server and add it to the list of servers.

Organizational Unit Structure

Here I created an OU structure in AD Users and Computers, that looked something like
SYS-255, and then under it the OU's Computers, Users, and Groups.

Adding File Server Resource Manager (FSRM) to FS01

In the All Servers tab of Server Manager, click on FS01 and right click on it. Then click on Add Roles and Features in that right-click menu. Then go to Server Roles, and check "File and Storage Services", "File and iSCSI Services", "File Server", and then finally, "File Server Resource Manager". Then finish the installation on the AD.

Opening Firewall on FS01

