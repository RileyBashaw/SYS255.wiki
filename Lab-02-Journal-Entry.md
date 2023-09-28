Lab 02

To start off, I am setting up Windows Server 2019.

The CPU, Memory, and HDD are locked for me, so I am unable to change the properties to what is configured in the Lab's instructions.
My machine is configured for 2 CPU cores, 4gb RAM, and one 60GB Drive.

Windows Server is also on Server 2016.

Server is named ad01-riley.

Network is set to Public by default.

Unable to change Public to Private, Server seems to set Public as hard default.

Windows Key is also unable to activate, unable to reach activation servers, however Server is able to connect to Google and ping.

Post Deployment Config is under the flag in Server Manager, Top right corner.

The DNS Server has changed to 127.0.0.1 so the Network can't connect to the internet.

Need a reverse lookup zone prior to setting up Host via New Resource Record.

Get ad01 and fw01 in reverse lookup by unchecking "Update PTR Record" Checkbox and applying.

Admin User Profile - riley.bashaw-adm












