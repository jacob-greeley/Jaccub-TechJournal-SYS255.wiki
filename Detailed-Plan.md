### Overview

For this lab it will be what I like to call a Cheat sheet for my Upcoming Assesment for this class. I will have everything that I find useful or necessary for this assessment, like commands tips/tricks and a network diagram on what the network should look like.

## Commands
Firewall
```bash
# From console menu:
1  # Assign interfaces (WAN=em0, LAN=em1)
2  # Set IP addresses
   # WAN: 10.0.17.107/24, Gateway: 10.0.17.2
   # LAN: 10.0.5.2/24
8  # Shell access

# Test connectivity
ping 10.0.17.2
ping 8.8.8.8
```


Windows 
```cmd

Show current directory | Get-Location
List files/folders | Get-ChildItem or ls
Change directory | Set-Location <path> or cd <path>
Create a file | New-Item <filename>
Create a folder | New-Item -ItemType Directory <foldername>
Delete a file | Remove-Item <filename>
Copy a file | Copy-Item <source> <destination>
Move a file | Move-Item <source> <destination>
Show running processes | Get-Process
Kill a process | Stop-Process -Name <process>
Network config (IP, DNS, etc.) | Get-NetIPConfiguration
Test network connection (ping) | Test-Connection <hostname>
Show PowerShell version | $PSVersionTable.PSVersion


```

Rocky Linux
```bash

Show current directory | pwd
List files/folders | ls
Change directory | cd <path>
Create a file | touch <filename>
Create a folder | mkdir <foldername>
Delete a file | rm <filename>
Delete a folder | rm -r <foldername>
Copy a file | cp <source> <destination>
Move a file | mv <source> <destination>
Show running processes | ps aux
Kill a process | kill <PID>
Network config (IP, DNS, etc.) | ip addr
Test network connection (ping) | ping <hostname>
Show system info | uname -a
Show Linux version | cat /etc/os-release
Update system | sudo dnf update

```
## Tips/Tricks

Network Info

ad01-jacob → 10.0.5.5

dhcp01-jacob → 10.0.5.3

fw01-jacob → 10.0.5.2

wks01-jacob → 10.0.5.101

***

#### 1. Active Directory Server (ad01-jacob)
```
Role: Domain Controller + DNS

Install AD DS role:

Server Manager → Add Roles and Features → Active Directory Domain Services.

Promote to Domain Controller:

New forest, domain name (e.g., jacob.local).

DNS setup (auto-installed with AD DS):

Ensure forward lookup zone jacob.local exists.

Add host (A) records if needed.

Set static IP:

IP: 10.0.5.5

Subnet Mask: 255.255.255.0

Gateway: 10.0.5.2

DNS: 10.0.5.5 (itself).
```
#### 2. DHCP Server (dhcp01-jacob)
```
Role: Assign IPs automatically.

Install DHCP Server role.

Authorize DHCP in AD.

Create a scope:

Name: Workstation Scope.

Start IP: 10.0.5.50

End IP: 10.0.5.200

Subnet Mask: 255.255.255.0

Default Gateway: 10.0.5.2

DNS Server: 10.0.5.5

Lease duration: 8 days (default).

Exclude IPs already assigned to servers/firewall (e.g., .1-.10).
```
#### 3. Firewall (fw01-jacob)
```
Role: Default Gateway + Network Security.

Set static IP:

Internal IP: 10.0.5.2

Subnet: 255.255.255.0

External IP: provided by upstream/ISP (e.g., 192.168.1.x).

Configure routing:

Internal → Internet via NAT.

Allow DNS (53), DHCP relay if needed, AD services (88, 389, 445, etc.).

Security policies:

Allow outbound workstation traffic.

Restrict inbound to only required services (RDP, management, etc.).
```
#### 4. Workstation (wks01-jacob)
```
Role: Domain-joined client.

Network config (auto via DHCP):

Gets IP like 10.0.5.101.

Subnet Mask: 255.255.255.0.

Gateway: 10.0.5.2.

DNS: 10.0.5.5.

Join to domain:

System Properties → Change settings → Domain: jacob.local.

Provide AD admin credentials.

Verify:

Log in with AD user account.

Test DNS resolution (ping ad01-jacob).

Test internet connectivity.
```
## Network Diagram

<img width="1260" height="605" alt="image" src="https://github.com/user-attachments/assets/d8b17c57-b1b4-4c86-b22c-badc65611794" />
This shows what the Network looks like all set up.