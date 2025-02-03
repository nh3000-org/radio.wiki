# Static IP

nano /etc/netplan/50-clout-init.yaml

network:

  version: 2

  ethernets:

    eth0:

      optional: true

      dhcp4: false

      addresses: [192.168.88.231/24]

      routes: 

        - to: default

          via: 192.168.88.1

      nameservers:

        addresses: [1.1.1.1, 8.8.8.8]

netplan apply

reboot

# SSH Access

Out of the box ssh is setup to use ssh keys.  I turn this off for local network access.

Nano /etc/ssh/sshd_config

#PubkeyAuthentication yes - Comment Out

PasswordAuthentication yes

KbdInteractiveAuthentication yes

systemctl restart ssh

# Install Postgresql 

apt install postgresql 

change user postgres passwod to postgres

sudo -u postgres psql

alter user postgres with password 'xxxxxxx'

# Setup Postgresql Replication






