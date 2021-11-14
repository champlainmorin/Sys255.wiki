## Creating a WordPress Blog in CentOS 7 with LAMP Stack

Ensure yum is up to date with the commands, “yum clean all” and “yum update”.
Then run the command, “sudo yum install httpd”, and the following commands: “sudo firewall-cmd --permanent --add-service=http -add-service=https” This sets up Apache and the firewall to allow web traffic through.
Now it’s time to enable and start Apache with, “sudo systemctl start httpd” and “sudo systemctl enable httpd”. Just remember to remove the default home page that Apache comes with.

MySQL time! Run the commands “sudo yum -y install mariadb-server” and “sudo systemctl start mariadb” and “sudo systemctl enable mariadb”
To secure MySQL, run the following, “mysql_secure_installation”, this is the entire command, and if it doesn’t work, try using sudo. 
Now PHP is where things get tricky. The default installation for PHP for CentOS7 doesn’t work properly, so there is a special set of commands necessary to install the latest version. First, run, “sudo yum install epel-release”, then add the repo with this command, “sudo yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm”. Make sure to also install the yum-utils package with the command, “sudo yum install yum-utils”. Now that the new repo is added, it must be enabled. This is done with the command “sudo yum-config-manager --enable remi-php72” and then, “sudo yum update”. 

To finally install PHP 7.2, run the command, “sudo yum install php72” and now restart httpd in order to have it recognize the new PHP.
Login as root, either from the get go or use “sudo su”. From there, run the command “mysql”. Now it is time to create a database.
Time to make the WordPress database. This can be started with the command whilst in SQL, “CREATE DATABASE wordpress;” From there, an admin user must be made, but first, a user must be made before adding any privileges to it. This is done with the command, “CREATE USER [USERNAME]@localhost IDENTIFIED BY ‘[PASSWORD]’;”. Then to add admin privileges, use the command, “GRANT ALL PRIVILEGES ON wordpress.* TO [USERNAME]@localhost IDENTIFIED BY ‘[PASSWORD]’;” Now just apply the changes with the command, “FLUSH PRIVILEGES;”. Then simply exit MySQL with the command “exit”. 
Time to actually install WordPress. From the root directory, run the command “sudo wget http://wordpress.org/latest.tar.gz”. To unzip the tarball, simply use the command “tar -xzvf latest.tar.gz”. This then creates a directory with the WordPress stuff in it. Now, using the rsync command (which keeps permissions), it is time to move the folder to the html directory, using the command, “sudo rsync -avP ~/wordpress/ /var/www/html/”. Now it’s high time to make a folder to allow for WordPress to have files uploaded to it. This can be done via, “sudo mkdir /var/www/html/wp-content/uploads”. Then also make sure to give Apache permission for WordPress files by running, “sudo chown -R apache:apache /var/www/html/*”.

Setting up WordPress. Firstly, navigate to the “/var/www/html/” directory. Then create a copy of the default configuration file via the command, “sudo cp wp-config-sample.php wp-config.php”. Then edit the wp-config.php file to define the name of the database, in this case, “wordpress” and then the admin username and admin password. Then save the file.

Now, if you run into an error that says the MySQL PHP extensions are not installed, which is probable, do the following: “sudo yum install php-mysqlnd” and then to ensure that it is installed correctly, run the command “php -m | grep mysqlnd” which should return the string “mysqlnd” if everything is in order. Then make sure to remember to restart httpd again.

Now that all of that is out of the way, you can log onto the domain name or IP address “/wp-admin”. This is where the rest of the setup happens.
