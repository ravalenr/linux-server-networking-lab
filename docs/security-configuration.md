# Security Configuration Documentation

## Overview

This document details all security measures, configurations, and best practices implemented in the Linux server networking project. Security was a key focus throughout the project, implementing multiple layers of defense.

---

## Table of Contents

1. [Firewall Configuration (UFW)](#firewall-configuration-ufw)
2. [Advanced Firewall (iptables)](#advanced-firewall-iptables)
3. [SSH Security](#ssh-security)
4. [Apache Web Server Security](#apache-web-server-security)
5. [Samba File Server Security](#samba-file-server-security)
6. [System Hardening](#system-hardening)
7. [Password Recovery & Physical Security](#password-recovery--physical-security)
8. [Security Testing](#security-testing)

---

## Firewall Configuration (UFW)

### UFW Overview

UFW (Uncomplicated Firewall) is a user-friendly frontend for iptables, providing simplified firewall management on Ubuntu systems.

### Installation & Setup

```bash
# Install UFW (pre-installed on Ubuntu Server)
sudo apt install ufw

# Check UFW status
sudo ufw status

# Enable UFW
sudo ufw enable

# Disable UFW (if needed)
sudo ufw disable
```

---

### Default Policies

```bash
# Set default policies
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Verify policies
sudo ufw status verbose
```

**Explanation:**
- **Deny Incoming:** Blocks all incoming connections by default (security best practice)
- **Allow Outgoing:** Allows all outgoing connections (for system updates, package downloads, etc.)

---

### UFW Rules - HTTP Access (Port 80)

#### Denying HTTP Access

```bash
# Deny HTTP traffic
sudo ufw deny http
# OR
sudo ufw deny 80/tcp

# Verify rule
sudo ufw status numbered
```

**Result:** Web server becomes inaccessible from external clients

**Test Command:**
```bash
# From host machine
curl http://192.168.x.x
# Expected: Connection timeout or refused
```

#### Allowing HTTP Access

```bash
# Allow HTTP traffic
sudo ufw allow http
# OR
sudo ufw allow 80/tcp

# Verify rule
sudo ufw status numbered
```

**Result:** Web server accessible again

---

### UFW Rules - SSH Access (Port 22)

#### Denying SSH Access

```bash
# Deny SSH traffic
sudo ufw deny ssh
# OR
sudo ufw deny 22/tcp

# Verify rule
sudo ufw status numbered
```

**Result:** SSH connections fail with timeout

**Test Command:**
```bash
# From host machine
ssh username@192.168.x.x
# Expected: Connection timeout
```

**⚠️ WARNING:** Never deny SSH on a remote server without console access!

#### Allowing SSH Access

```bash
# Allow SSH traffic
sudo ufw allow ssh
# OR
sudo ufw allow 22/tcp

# Verify rule
sudo ufw status numbered
```

**Best Practice:** Allow SSH from specific IP addresses only:
```bash
sudo ufw allow from 192.168.1.100 to any port 22
```

---

### UFW Rules - Docker Container (Port 8080)

```bash
# Allow Docker container access
sudo ufw allow 8080/tcp

# Verify
sudo ufw status
```

---

### UFW Advanced Rules

#### Allow from Specific IP Address

```bash
# Allow all traffic from specific IP
sudo ufw allow from 192.168.1.100

# Allow specific port from specific IP
sudo ufw allow from 192.168.1.100 to any port 22
```

#### Allow from Subnet

```bash
# Allow entire subnet
sudo ufw allow from 192.168.1.0/24
```

#### Port Range

```bash
# Allow port range
sudo ufw allow 3000:3999/tcp
```

#### Delete Rules

```bash
# Show numbered rules
sudo ufw status numbered

# Delete rule by number
sudo ufw delete 2

# Delete rule by specification
sudo ufw delete allow 80/tcp
```

---

### UFW Status & Monitoring

```bash
# View current status
sudo ufw status

# View detailed status
sudo ufw status verbose

# View numbered rules
sudo ufw status numbered

# View raw iptables rules
sudo iptables -L -n -v
```

---

## Advanced Firewall (iptables)

### iptables Overview

iptables is the underlying firewall utility in Linux. UFW is a frontend for iptables. Direct iptables configuration provides granular control.

### Basic iptables Commands

```bash
# View current rules
sudo iptables -L

# View rules with line numbers
sudo iptables -L --line-numbers

# View rules in numeric format
sudo iptables -L -n

# View rules with packet/byte counters
sudo iptables -L -v
```

---

### iptables Challenge - Blocking SSH

```bash
# Block all incoming SSH connections
sudo iptables -A INPUT -p tcp --dport 22 -j DROP

# Verify rule
sudo iptables -L INPUT -v

# Test from host
ssh username@192.168.x.x
# Expected: Connection timeout
```

**Result:** SSH connections blocked at packet level

---

### iptables Challenge - Allowing HTTP

```bash
# Allow HTTP traffic
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT

# Verify rule
sudo iptables -L INPUT -v

# Test from host
curl http://192.168.x.x
# Expected: Successful connection
```

---

### iptables Rule Chains

**Three main chains:**
1. **INPUT:** Incoming packets destined for the server
2. **OUTPUT:** Outgoing packets from the server
3. **FORWARD:** Packets routed through the server

### iptables Policies

```bash
# Set default policies
sudo iptables -P INPUT DROP
sudo iptables -P OUTPUT ACCEPT
sudo iptables -P FORWARD DROP
```

---

### Saving iptables Rules

```bash
# Install iptables-persistent
sudo apt install iptables-persistent

# Save current rules
sudo netfilter-persistent save

# Reload rules
sudo netfilter-persistent reload

# Manual save
sudo iptables-save > /etc/iptables/rules.v4
```

---

### Deleting iptables Rules

```bash
# Delete by line number
sudo iptables -D INPUT 1

# Flush all rules
sudo iptables -F

# Flush specific chain
sudo iptables -F INPUT
```

---

## SSH Security

### SSH Configuration File

Location: `/etc/ssh/sshd_config`

### Basic SSH Security Settings

```bash
# Edit SSH config
sudo nano /etc/ssh/sshd_config

# Recommended settings:
Port 22                        # Default port (consider changing)
PermitRootLogin no             # Disable root login
PasswordAuthentication yes     # Use keys instead (more secure)
PubkeyAuthentication yes       # Enable key-based auth
X11Forwarding no               # Disable if not needed
MaxAuthTries 3                 # Limit login attempts
ClientAliveInterval 300        # Timeout idle sessions
ClientAliveCountMax 2          # Maximum idle keepalives

# Restart SSH service
sudo systemctl restart sshd
```

---

### SSH Key-Based Authentication (Best Practice)

**On Client Machine:**
```bash
# Generate SSH key pair
ssh-keygen -t ed25519 -C "your_email@example.com"

# Copy public key to server
ssh-copy-id username@192.168.x.x
```

**On Server:**
```bash
# Verify authorized_keys
cat ~/.ssh/authorized_keys

# Set proper permissions
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

**Disable Password Authentication After Key Setup:**
```bash
sudo nano /etc/ssh/sshd_config
# Set: PasswordAuthentication no
sudo systemctl restart sshd
```

---

### SSH Security Hardening

#### Change Default SSH Port

```bash
# Edit SSH config
sudo nano /etc/ssh/sshd_config

# Change port
Port 2222

# Update firewall
sudo ufw allow 2222/tcp
sudo ufw delete allow 22/tcp

# Restart SSH
sudo systemctl restart sshd
```

#### Limit SSH Access by IP

```bash
# Allow SSH only from specific IP
sudo ufw allow from 192.168.1.100 to any port 22

# Or use /etc/hosts.allow
echo "sshd: 192.168.1.100" | sudo tee -a /etc/hosts.allow
echo "sshd: ALL" | sudo tee -a /etc/hosts.deny
```

---

### SSH Encryption Verification

**Wireshark Capture Results:**
- All SSH traffic encrypted
- Payload not readable in packet capture
- Only metadata visible (source/destination IP, port)
- Demonstrates effectiveness of SSH vs. unencrypted protocols (Telnet, FTP)

---

## Apache Web Server Security

### Basic Apache Hardening

```bash
# Hide Apache version information
sudo nano /etc/apache2/conf-available/security.conf

# Set these values:
ServerTokens Prod
ServerSignature Off

# Enable configuration
sudo a2enconf security
sudo systemctl restart apache2
```

---

### Disable Directory Listing

```bash
# Edit Apache config
sudo nano /etc/apache2/apache2.conf

# Ensure Options does NOT include Indexes:
<Directory /var/www/html>
    Options -Indexes
    AllowOverride None
    Require all granted
</Directory>

# Restart Apache
sudo systemctl restart apache2
```

---

### HTTP → HTTPS Redirect (Future Enhancement)

```bash
# Install Let's Encrypt Certbot
sudo apt install certbot python3-certbot-apache

# Obtain certificate
sudo certbot --apache -d example.com

# Auto-renewal
sudo certbot renew --dry-run
```

---

## Samba File Server Security

### Samba User Authentication

```bash
# Create Samba user (must be existing Linux user)
sudo smbpasswd -a username

# Set password
# Enter password twice

# Enable Samba user
sudo smbpasswd -e username
```

---

### Samba Share Permissions

**In /etc/samba/smb.conf:**

```ini
[samba-folder]
path = /home/samba-folder
browseable = yes
read only = no
valid users = username          # Only specific user can access
create mask = 0760              # File creation permissions
directory mask = 0770           # Directory creation permissions
```

**File System Permissions:**
```bash
# Set ownership
sudo chown username:username /home/samba-folder

# Set permissions
sudo chmod 0770 /home/samba-folder
```

---

### Samba Security Best Practices

1. **Use valid users:** Restrict access to specific users
2. **Disable guest access:** `guest ok = no`
3. **Use encrypted passwords:** `encrypt passwords = yes`
4. **Limit shares:** Only share necessary directories
5. **Regular updates:** Keep Samba updated

---

## System Hardening

### Regular Updates

```bash
# Update package lists
sudo apt update

# Upgrade packages
sudo apt upgrade -y

# Automatic security updates
sudo apt install unattended-upgrades
sudo dpkg-reconfigure unattended-upgrades
```

---

### Disable Unnecessary Services

```bash
# List running services
systemctl list-units --type=service --state=running

# Disable unnecessary services
sudo systemctl disable <service_name>
sudo systemctl stop <service_name>
```

---

### Strong Password Policy

```bash
# Install password quality checker
sudo apt install libpam-pwquality

# Edit password policy
sudo nano /etc/security/pwquality.conf

# Example settings:
minlen = 12           # Minimum password length
dcredit = -1          # Require at least 1 digit
ucredit = -1          # Require at least 1 uppercase
lcredit = -1          # Require at least 1 lowercase
ocredit = -1          # Require at least 1 special char
```

---

### User Account Management

```bash
# Lock user account
sudo usermod -L username

# Unlock user account
sudo usermod -U username

# Set password expiration
sudo chage -M 90 username

# View password status
sudo chage -l username
```

---

## Password Recovery & Physical Security

### GRUB Password Recovery Process

**Steps Performed:**
1. Reboot server and access GRUB bootloader
2. Edit boot parameters (press 'e')
3. Modify kernel line: add `init=/bin/bash` or `rw init=/bin/bash`
4. Boot with modified parameters (Ctrl+X)
5. Drop into root shell
6. Reset password: `passwd username`
7. Reboot: `exec /sbin/init`

---

### Security Implications

**⚠️ CRITICAL SECURITY CONCERN:**

Anyone with physical access to the server can:
- Reset passwords via GRUB
- Boot from live USB
- Access unencrypted data
- Modify system files

**Mitigation Strategies:**

#### 1. Password-Protect GRUB

```bash
# Generate password hash
grub-mkpasswd-pbkdf2

# Edit GRUB config
sudo nano /etc/grub.d/40_custom

# Add:
set superusers="root"
password_pbkdf2 root <generated_hash>

# Update GRUB
sudo update-grub
```

#### 2. Enable Full Disk Encryption (LUKS)

- Encrypt disk during OS installation
- Requires passphrase at boot
- Protects data even with physical access

#### 3. Secure Boot Settings

- Enable BIOS/UEFI password
- Disable boot from USB/CD
- Set boot device order

#### 4. Physical Security

- Lock server room
- Use cable locks for hardware
- Implement access logs
- Use surveillance cameras

---

## Security Testing

### Port Scanning (External Testing)

```bash
# Install nmap
sudo apt install nmap

# Scan server from client
nmap -sV 192.168.x.x

# Expected open ports:
# 22/tcp (SSH)
# 80/tcp (HTTP)
# 8080/tcp (Docker)
# 445/tcp (Samba)
```

---

### Vulnerability Assessment

**Performed Tests:**
1. Firewall blocking unauthorized ports
2. SSH encryption working
3. No root login via SSH
4. Samba authentication required
5. Services running with minimal privileges

---

### Security Monitoring

```bash
# View authentication logs
sudo tail -f /var/log/auth.log

# View failed login attempts
sudo grep "Failed password" /var/log/auth.log

# View firewall logs
sudo tail -f /var/log/ufw.log

# View Apache access logs
sudo tail -f /var/log/apache2/access.log

# View Apache error logs
sudo tail -f /var/log/apache2/error.log
```

---

## Security Checklist

- [x] Firewall enabled (UFW/iptables)
- [x] SSH configured and secured
- [x] Unnecessary services disabled
- [x] Strong password policy implemented
- [x] Regular security updates scheduled
- [x] File server authentication configured
- [x] System logs monitored
- [x] Physical security considerations documented
- [x] Port scanning performed
- [x] Encryption verified (SSH)

---

## Security Incident Response

### If Server is Compromised:

1. **Disconnect from network immediately**
2. **Document everything** (logs, timestamps, activities)
3. **Preserve evidence** (don't delete logs)
4. **Identify entry point** (review firewall/auth logs)
5. **Reinstall from clean backup**
6. **Change all passwords**
7. **Update security policies**

---

## References

- Ubuntu Security Guide: https://ubuntu.com/security
- CIS Benchmarks: https://www.cisecurity.org/cis-benchmarks
- NIST Cybersecurity Framework
- OWASP Security Guidelines

---

**Last Updated:** October 2025  
**Author:** Rafael Valentim Ribeiro  
**Classification:** Educational Project - CCT College Dublin