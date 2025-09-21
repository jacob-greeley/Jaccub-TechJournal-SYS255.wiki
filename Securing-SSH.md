### Overview

In this lab I secured SSH from remote root access to protect the system from someone attempting to log into root through SSH.


### Steps to Secure SSH from remote root access

Use the following command 

```bash
sudo vi /etc/ssh/sshd_config
```
look for the line with "PermitRootLogin" and change it to
```bash
PermitRootLogin no
```

After making this change and Saving and quiting run the following command

```bash
sudo systemctl restart sshd
```

After doing these steps the DHCP server should be protected from SSH root login

### Other Things

Difference between /var/log/btmp and journalctl -u sshd

/var/log/btmp is a binary log file that exclusively records failed login attempts from all services system-wide and must be read with the lastb command, this makes it really ideal for quickly identifying brute-force attacks or repeated failed authentication attemps. While on the other hand, journalctl -u sshd tells you the complete story of everything that SSH is doing and why, this makes it more valuable for troubleshooting SSH problems but less effcient for spotting failed login patterens across all services.

