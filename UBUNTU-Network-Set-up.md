# Summary 


# Netplan 
Set up a static IP address using Netplan.

First, install netplan `sudo apt-get install netplan`

in `/etc/netplan/50-cloud-init.yaml`
Change the settings to resemble the following:
`network:
     ethernets: 
         ens160:
            dhcp4: false
          addresses: [IP separated by commas]
          gateway4: [default gateway]
          nameservers:
               addresses: [IP separated by commas]
      version: 2`




Set the hostname 
`hostnamectl set-hostname [hostname]`


# Join Ubuntu to domain
` sudo apt-get install ntpdate
 sudo ntpdate -q your_domain_name
 sudo ntpdate your_domain_name`

To fully add Ubuntu to the domain use 
`sudo apt-get install samba krb5-config krb5-user winbind libpam-winbind libnss-winbind`

FOLATER
`ssh-keygen -t rsa -C "username" `
https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-1604 
