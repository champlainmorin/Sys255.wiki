Setting up File Permissions

Step one is creating a group, which can be done simply by the command "groupadd -g [group ID] [group name]". Then to add a user to a group, do "usermod -a -G [groupname] [username]". To then check the users in a group, the command "getent group [groupname]" works wonders. 

This is a fun aspect that I finally understood after much trial and error. Essentially, there are three main kinds of permissions, those for the user or owner, those for groups, and then those for anyone else. In order to edit any of these three's permissions, one must do the following command "chmod -[u (For user/owner), g (For groups), and o (For Other)][-/+][r (read), w (write), x (eXecute)] [file or directory name]". To make the group an owner of a file or directory do "chgrp [groupname] [file or directory name]". 

Here are some quick and simple commands to get started:

"chmod ugo-rwx [file or directory name]" this removes all permissions from the item such that no one can access it.
"chmod ugo+rwx [file or directory name]" this adds all permissions to everyone for the given item.

Here's how to change ownership: "chown [username] [file or directory name]".

Remember, the plus adds the permissions, and the minus gets rid of the permissions.