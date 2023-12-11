## LAB WAS DONE WITH BLOG01 RATHER THAN WEB01

Troubles:

Doing the script for PHP, I realized that the initial mistake I made was not clarifying that it was PHP at the top of the script.

I had difficulty trying to get the PHP script to execute, and I figured out two things:
I was still trying to get the PHP script to work while using it in index.html.
I needed to delete the index.html file in order to get index.php to work.

I created a new file called index.php and deleted the old one, once the script was written I restarted my httpd service and started it again, which got it working.

 

## JOINING THE DOMAIN

The Linux Domain join was quite simple.
Add the domain to your system using nmtui - (riley.local)
Use the following command to be able to join - "sudo yum install -y realmd samba samba-common oddjob-mkhomedir sssd"

Then, join the Domain:

"realm join --user=riley.bashaw-adm@riley.local riley.local"

Then use the following command to check if it's added:

"realm-list"

You will be able to see it's joined the domain by checking ad02-riley under Active Directory Users and Computers under the "Computers" section,, where you should see "blog01-riley"


## Apache Installation

The Apache installation was simple:

After the base system is setup, use "sudo yum install httpd"

Once completed, allow the firewall to allow through ports 80/tcp and 443/tcp

"firewall-cmd --zone=public --add-port=80/tcp --permanent"
"firewall-cmd --zone=public --add-port=443/tcp --permanent"

You can check the success of this by reloading the firewall via "firewall-cmd --reload" and then "sudo firewall-cmd --list-all"

Finally, use "systemctl enable httpd" to enable the httpd service, and then "systemctl start httpd" and "systemctl status httpd" to check the status.

If all goes well you should have a functioning webpage!
Go to your workstation and in the browser type "HTTP://blog01-riley/" and you should see the testing page!