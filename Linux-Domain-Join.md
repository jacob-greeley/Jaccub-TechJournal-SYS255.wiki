# Linux Domain Join using realmd (Rocky Linux)
This guide shows the commands needed to join a Rocky Linux machine to an Active Directory domain using realmd.
## Install Required Packages
First, install the necessary packages for domain joining:
```bash
sudo dnf install realmd sssd oddjob oddjob-mkhomedir adcli samba-common-tools krb5-workstation
```
## Discover the Domain
Discover the Active Directory domain to verify connectivity:
```bash
sudo realm discover JACOB.LOCAL
```
Replace `JACOB.LOCAL` with your actual domain name. This command will show domain information including required packages and configuration.
## Join the Domain
**Important Note:** Both the username AND domain MUST be in ALL CAPITAL LETTERS (e.g., JACOB.GREELEY-ADM@JACOB.LOCAL and JACOB.LOCAL) when running the join command. This is required for proper authentication.

Join the Rocky Linux machine to the Active Directory domain:
```bash
sudo realm join --user=JACOB.GREELEY-ADM@JACOB.LOCAL JACOB.LOCAL
```
You will be prompted for the administrator password. The `--user` parameter specifies the domain administrator account.

Alternatively, to join with automatic ID mapping:
```bash
sudo realm join --user=JACOB.GREELEY-ADM@JACOB.LOCAL JACOB.LOCAL --automatic-id-mapping
```
## Verify Domain Membership
Check that the system has successfully joined the domain:
```bash
sudo realm list
```
This will display current domain configuration and membership status.

Verify domain user authentication:
```bash
id username@JACOB.LOCAL
```
Replace `username@JACOB.LOCAL` with an actual domain user account.
## Additional Configuration Commands
### Allow Specific Users or Groups
Permit only certain domain users to login:
```bash
sudo realm permit user@JACOB.LOCAL
```
Permit a domain group:
```bash
sudo realm permit -g 'Domain Admins'
```
### Deny Access
Revoke access for a specific user:
```bash
sudo realm deny user@JACOB.LOCAL
```
## Leave the Domain
To remove the machine from the domain:
```bash
sudo realm leave JACOB.LOCAL
```