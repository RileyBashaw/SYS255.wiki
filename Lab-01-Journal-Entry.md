For the start of the lab I added the LAN address to my PFSense VM since the LAN was missing.

configured the VM to use em0 for the WAN (Wide Area Network).

Also configured the LAN to em1, fw01 needed to be restarted for the LAN address addition to be added.

I was able to find the WAN IP I wanted to use by going into the assigned IPs section of the course.

After finding my assigned IP I set it up as the WAN.

Changed This PC to wks01-riley

Setup Windows 10 PC wks01 with network by going through the adapter properties and selecting TCP/IPV4.


Tech terms I found interesting were:

Tracert (Traceroute) - used for tracing the amount of hops 3 packets take to get from your computer to the destination and back to your PC. If the connection exceeds 600ms proves an issue with connectivity.
https://supportcenter.lexisnexis.com/app/answers/answer_view/a_id/1088078/~/running-a-traceroute 

I found PFSense interesting because it is used for both Firewalls and routers, as well as additional stuff such as VLANS, Dynamic DNS, and WireGuard for VPN hosting. It's interesting to know that it has so much expandability and use cases it has, given it is also accessible via a web-based interface.

vSphere is interesting because it allows for vmotion and 100% uptime as well as VM backups, snapshots, and more. However, some cons are it doesn't allow for Virtual TPM unless you have enterprise licensing, vcenter has been getting more and more complex with updates, and there isn't a lot of plugin options.








