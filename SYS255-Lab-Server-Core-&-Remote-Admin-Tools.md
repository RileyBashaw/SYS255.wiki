Ran into an issue to start where I was unable to join fs01-riley machine to my domain.
It was resolved by signing in to riley.bashaw-adm rather than riley/riley-adm as it suggested in the format for the lab.

Ran into yet another issue where I was unable to get fs01-riley to join my servers for the longest time. Changed the network settings, reapplied settings for the DNS, etc. What finally fixed it was rebooting the fs01 system!

Make sure to restart your Windows 10 Server (ad02-riley) before running command to make sure the previous changes were applied properly for the file server add-on.

Note:
Local Path to share: C:\Shares\Sales
Remote path to share: \\FS01-riley\Sales

You must remove all users In order to make sure that only those who are within Sales-Users are able to read and write to the folder.

Deliverable 5:
Reference: https://activedirectorypro.com/map-network-drives-with-group-policy/

I was able to get this drive mapped by following the steps within this webpage.

I first created a new GPO in SYS-255 under users for Group Policy Management.

I then edited this GPO where it showed the drive maps.

I then created a new mapped drive and set the location as \\FS01-riley\Sales and used the S drive.

I then set it to Run in Logged-on user's security context and Item-level targeting.

I set the targeting for OU=Users,OU=SYS-255,DC=riley,DC=local.

I applied all of this and was able to successfully see my S drive as Alice!

![image](https://github.com/RileyBashaw/SYS255/assets/112733012/4ec9d426-3ac4-4cf5-bd49-cac74e905884)
Here you can see Alice is able to access the drive!

![image](https://github.com/RileyBashaw/SYS255/assets/112733012/3e722577-2c46-4257-94e5-7c8c2a22236e)
Bob is unable to access it!


