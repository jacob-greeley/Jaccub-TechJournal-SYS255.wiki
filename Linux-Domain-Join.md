# Linux Domain Join using realmd

This guide shows the commands needed to join a Linux machine to an Active Directory domain using realmd.

## Install Required Packages

First, install the necessary packages for domain joining:

```bash
sudo yum install realmd sssd oddjob oddjob-mkhomedir adcli samba-common-tools krb5-workstation
```

For Debian/Ubuntu systems:

```bash
sudo apt-get install realmd sssd sssd-tools adcli krb5-user packagekit samba-common-bin
```

## Discover the Domain

Discover the Active Directory domain to verify connectivity:

```bash
sudo realm discover domain.local
```

Replace `domain.local` with your actual domain name. This command will show domain information including required packages and configuration.

## Join the Domain

Join the Linux machine to the Active Directory domain:

```bash
sudo realm join --user=administrator domain.local
```

You will be prompted for the administrator password. The `--user` parameter specifies the domain administrator account.

Alternatively, to join with a specific user and enable home directory creation:

```bash
sudo realm join --user=administrator domain.local --automatic-id-mapping
```

## Verify Domain Membership

Check that the system has successfully joined the domain:

```bash
sudo realm list
```

This will display current domain configuration and membership status.

Verify domain user authentication:

```bash
id username@domain.local
```

Replace `username@domain.local` with an actual domain user account.

## Additional Configuration Commands

### Allow Specific Users or Groups

Permit only certain domain users to login:

```bash
sudo realm permit user@domain.local
```

Permit a domain group:

```bash
sudo realm permit -g 'Domain Admins'
```

### Deny Access

Revoke access for a specific user:

```bash
sudo realm deny user@domain.local
```

## Leave the Domain

To remove the machine from the domain:

```bash
sudo realm leave domain.local
```