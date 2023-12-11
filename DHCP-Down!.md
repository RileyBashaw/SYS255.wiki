In order to get DHCP back up, I decided to get it running using Server Manager.

On ad02-riley, install DHCP services on fs01-riley under Add Roles and Features Wizard.

Next, wait for it to install, and then after the installation is complete, finish the configuration by adding your user name for credentials. It should automatically add it for you.
![image](https://github.com/RileyBashaw/SYS255/assets/112733012/2aa21563-f833-4941-8ac3-5100341e8628)

After completion, go to fs01-riley in order to install the DHCP package.

I used this reference for the following configuration:
https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server?tabs=powershell

You then want to use the command "powershell" once in the terminal.
![image](https://github.com/RileyBashaw/SYS255/assets/112733012/9fcf7b38-563d-496d-bfa0-dd2fe95876ff)

You then want to type in "Install-WindowsFeature DHCP -IncludeManagementTools"

If successful, it will say "True" within the text given back.

Now, use the command "Get-DhcpServerInDc"

Upon success you should receive the following text:
![image](https://github.com/RileyBashaw/SYS255/assets/112733012/cd8f755a-1326-4df5-8072-f4dc60a860de)

Reference for the following:
https://learn.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverv4scope?view=windowsserver2022-ps

You will now want to create a new IPv4 Scope, do so by typing "Add-DhcpServerv4SCope -Name "riley" -StartRange 10.0.5.100 -EndRange 10.0.5.150 -SubnetMask 255.255.255.0"

You then want to add the DHCP feature to get the GUI within your active directory server (ad02-riley).

Go back to Add Roles and Features, and add DHCP Server Tools under "Features". Make sure you are adding this to your active directory server(ad02-riley).

Once finished, you will see that DHCP has been added to your tools within the Server Manager.
![image](https://github.com/RileyBashaw/SYS255/assets/112733012/7e9e54ed-5c50-4436-aa48-36e73008692f)

Add fs01-riley server to the DHCP.
![image](https://github.com/RileyBashaw/SYS255/assets/112733012/fa73ef00-b78c-4e5c-9abc-c1dd598c15ae)

Then once added, go to New Scope under DHCP > FS01-riley under Servers, and right click on "IPv4"

![image](https://github.com/RileyBashaw/SYS255/assets/112733012/a58a2c94-e91e-4a91-9f89-31d3f03c2031)

Go through the setup wizard and add the name "riley"

(Only fill out what is mentioned)

Set the Start IP as 10.0.5.100, and End IP as 10.0.5.150. Set the Subnet length as 24 so it's 255.255.255.0.

Add the default Gateway (10.0.5.2)

Once completed, you should find that under the IPv4 Category, you will see the Scope successfully added, click on "Address Pool" to verify!
![image](https://github.com/RileyBashaw/SYS255/assets/112733012/e13f7c92-98ca-496f-b437-f81c5d3c84e3)




