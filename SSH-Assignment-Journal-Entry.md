First you use this command:
sudo nano /etc/ssh/sshd_config

Then locate this directive, found in 'sshd_config"
PermitRootLogin yes

To disable root login:
PermitRootLogin no

You can then change and exit by using Ctrl + O or Ctrl + X

To restart the services, use:

Sudo systemctl restart ssh

