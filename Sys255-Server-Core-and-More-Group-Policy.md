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

VERY IMPORTANT, in FS01 (which is Windows Server Core), run the command 'netsh advfirewall firewall set rule group="Remote File Server Resource Manager Management" new enable=yes'. MAKE SURE TO REMEMBER TO WRITE FIREWALL TWICE, ONCE IN ADVFIREWALL AND THEN RIGHT AFTER; FIREWALL. DON'T MAKE THAT MISTAKE AGAIN, DOUBLE CHECK COMMANDS COMPLETELY! 

Using FSRM from AD

Now when in the File and Storage Services tab of the Server Manager, you should be able to right click FS01 and open the File Server Resource Manager. If it doesn't work, you ran the command wrong! 

Creating a Share on FS01

In the same File and Storage Services tab, right click the open area under the shares word. Then click new share. Choose FS01 from the list, and then go through creating the share with a name and make sure to write down or remember the remote path to the share, along with the local path if you are using it locally. You can then set the share settings such that only a certain group or user can open it, which in the lab was a group named Sales-Users. 

More Group Policy

Getting group policy to apply is the bane of my existence. It wasn't hard to make a GP with mapping the network drive on login, but applying it was. I ended up creating and linking the GP under the SYS255 OU, and then it magically worked, but when it was in the groups OU, it didn't. Don't know what I did wrong.

PLEASE SET DNS TO BE YOUR AD AND NOT YOUR FIREWALL FOR THE LOVE OF GOD