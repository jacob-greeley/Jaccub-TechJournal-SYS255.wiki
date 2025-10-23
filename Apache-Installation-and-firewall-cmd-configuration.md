# Apache Installation and firewall-cmd Configuration

## Overview
This guide provides step-by-step instructions for installing Apache HTTP Server on Rocky Linux, configuring the service to start automatically, and setting up firewall rules using `firewall-cmd` to allow HTTP and HTTPS traffic.

## Prerequisites
- Rocky Linux system with root or sudo privileges
- Active internet connection
- Terminal access

---

## Step 1: Install Apache HTTP Server

### Install the httpd package
On Rocky Linux, Apache is provided through the `httpd` package.

```bash
sudo dnf install httpd -y
```

**Note:** Rocky Linux uses `dnf` as its package manager. The `-y` flag automatically answers "yes" to installation prompts.

---

## Step 2: Start and Enable Apache Service

### Start the Apache service
```bash
sudo systemctl start httpd
```

### Enable Apache to start on boot
```bash
sudo systemctl enable httpd
```

### Verify Apache is running
```bash
sudo systemctl status httpd
```

**Expected Output:** The service should show as "active (running)" in green.

---

## Step 3: Configure Firewall with firewall-cmd

Rocky Linux uses `firewalld` by default. You need to allow HTTP (port 80) and HTTPS (port 443) traffic through the firewall.

### Allow HTTP traffic (port 80)
```bash
sudo firewall-cmd --permanent --add-service=http
```

### Allow HTTPS traffic (port 443)
```bash
sudo firewall-cmd --permanent --add-service=https
```

### Reload firewall to apply changes
```bash
sudo firewall-cmd --reload
```

### Verify firewall rules
```bash
sudo firewall-cmd --list-all
```

**Note:** The `--permanent` flag ensures the rules persist after a reboot. The `--reload` command applies the changes immediately without disrupting existing connections.

---

## Step 4: Test Apache Installation

### Check if Apache is serving content
Open a web browser and navigate to your server's IP address:

```
http://your-server-ip
```

You should see the default Apache test page with the Rocky Linux branding.

### Alternative: Test from command line
```bash
curl http://localhost
```

---

## Rocky Linux Specific Notes

- **Package Name:** Apache is called `httpd` on Rocky Linux (not `apache2` as in Debian-based systems)
- **Service Name:** The service is managed as `httpd` in systemctl commands
- **Default Document Root:** `/var/www/html/`
- **Configuration Files:** Main config at `/etc/httpd/conf/httpd.conf`
- **Firewalld:** Rocky Linux uses `firewalld` by default, not `ufw`
- **SELinux:** Rocky Linux has SELinux enabled by default, which may require additional configuration for custom web directories

---

## Quick Reference Commands

| Task | Command |
|------|----------|
| Install Apache | `sudo dnf install httpd -y` |
| Start service | `sudo systemctl start httpd` |
| Enable on boot | `sudo systemctl enable httpd` |
| Check status | `sudo systemctl status httpd` |
| Allow HTTP | `sudo firewall-cmd --permanent --add-service=http` |
| Allow HTTPS | `sudo firewall-cmd --permanent --add-service=https` |
| Reload firewall | `sudo firewall-cmd --reload` |
| List firewall rules | `sudo firewall-cmd --list-all` |

---

## Troubleshooting

### Apache won't start
```bash
sudo journalctl -xeu httpd
```
Check the logs for specific error messages.

### Cannot access web page
1. Verify Apache is running: `sudo systemctl status httpd`
2. Check firewall rules: `sudo firewall-cmd --list-all`
3. Verify SELinux is not blocking: `sudo ausearch -m avc -ts recent`

### Firewall changes not applying
Ensure you used the `--permanent` flag and ran `--reload`:
```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

---

## Additional Resources
- [Rocky Linux Documentation](https://docs.rockylinux.org/)
- [Apache HTTP Server Documentation](https://httpd.apache.org/docs/)
- [firewalld Documentation](https://firewalld.org/documentation/)