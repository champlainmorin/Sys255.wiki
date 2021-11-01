What the heck, someone stole my whole 2U DHCP server! 

Alright, this do be real easy, on domain controller, under Features of Add Roles and Features, under RSAT (Remote Server Administration Tools), under RAT, install DHCP server tools. Then on FS01, add the server role of DHCP server. From there, complete the DHCP wizard, and then make a scope in the DHCP manager for FS01 in the domain controller (AD). Don't forget to authorize the DHCP server either.

ADD THE ONLY DNS SERVER, OR PRIMARY DNS SERVER, AS THE LOCAL DNS SERVER. IN THIS CASE, THE DOMAIN CONTROLLER!!!