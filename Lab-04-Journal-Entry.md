Used "Esc" key to get out of editing mode for VI to insert text into file, and :wq to save and quit.

Exit twice in order to leave an SSH Server and get out of Temp Root access.

Reload Firewall with firewall-cmd --reload

firewall-cmd --list-all for listing firewalls.

firewall-cmd --add-service=dhcp --permanent to add DHCP service to Firewall.

Sudo allows for raising privs (root)

cat allows for writing file /var/log/messages

| allows for sending ouput of previous command to the next, also called a 'pipe'.

Adding additional parameters to the config file can be done using (sudo vim /etc/dhcp/dhcpd.conf).


Deliverable 5:
DHCP Discover is used when a given device is needing to connect to a network and needs an IP, so it sends the discover packet to request the IP from the DHCP server.

The DHCP Offer is used to allow the DHCP server to respond with this packet and give the IP to a device that requests it.

The DHCP Acknowledge is where the DHCP server sends the DHCP Acknowledgement packet where it confirms that the IP address is assigned to the client that requested it.



