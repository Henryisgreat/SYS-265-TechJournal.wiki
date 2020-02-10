# Summary 


# Netplan 
Set up a static IP address using Netplan.

First, install netplan `sudo apt-get install netplan`

in `/etc/netplan/50-cloud-init.yaml`
Change the settings to resemble the following:


Set the hostname 
`hostnamectl set-hostname docker01-henry`
