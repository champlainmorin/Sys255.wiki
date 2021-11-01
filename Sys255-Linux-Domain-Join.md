Alright, so this one isn't so bad, it's just an exceptionally long command sequence. 
First, run "sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd". This installs samba and realm which allows a Linux device to join a Windows domain. Then simply run the command, "realm join --user=[DOMAIN ADMIN USERNAME]@[THE DOMAIN].local [THE DOMAIN].local". This joins the domain with the credentials of that domain's domain administrator. Then the command, "realm list", lists all the relevant information about the domain the computer is on.

One can then SSH into the Linux box using any domain credentials using the command "ssh [DOMAIN ACCOUNT USERNAME]@[DOMAIN].local@[HOSTNAME OF SERVER]".
So I ran the command "ssh zachary.morin-adm@zach.local@web01-zach".