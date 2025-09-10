## Overview of Lab 03 | Linux




***
## Useful commands
```bash
sudo useradd -m username
passwd username
usermod -aG wheel username
```
## Steps In Lab-03 | 


**Commands used to connect dhcp-jacob to the network**
```bash
setting hostname
sudo hostnameclt set-hostname [name]

Configuring IP Address

-list network interfaces
nmcli device status

Assigning a static IP to the interface

sudo nmcli con mod ens18 ipv4.addresses 10.0.5.3/24
sudo nmcli con mod ens18 ipv4.gateway 10.0.5.2
sudo nmcli con mod ens18 ipv4.dns "10.0.5.5"
sudo nmcli con mod ens18 ipv4.dns-search "jacob.local"
sudo nmcli con mod ens18 ipv4.method manual
```
After connecting, ping google.com to test, then create a PTR record and an A record


***

## Things I did not know 



*** 

## Links Used