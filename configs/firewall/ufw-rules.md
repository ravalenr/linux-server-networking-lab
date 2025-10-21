# UFW Firewall Rules Documentation

## Overview

This document contains all UFW (Uncomplicated Firewall) rules and configurations implemented on the Ubuntu Server.

---

## Installation & Setup

```bash
# Install UFW (usually pre-installed)
sudo apt install ufw

# Check UFW status
sudo ufw status

# Enable UFW
sudo ufw enable

# Disable UFW
sudo ufw disable
```

---

## Default Policies

```bash
# Set default policies
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Verify
sudo ufw status verbose
```

**Explanation:**
- `deny incoming`: Block all incoming connections by default
- `allow outgoing`: Allow all outgoing connections

---

## Active Rules Configuration

### Allow SSH (Port 22)

```bash
# Allow SSH from anywhere
sudo ufw allow ssh
# OR
sudo ufw allow 22/tcp

# Allow SSH from specific IP only
sudo ufw allow from 192.168.1.100 to any port 22

# Allow SSH from subnet
sudo ufw allow from 192.168.1.0/24 to any port 22
```

### Allow HTTP (Port 80)

```bash
# Allow HTTP traffic
sudo ufw allow http
# OR
sudo ufw allow 80/tcp

# Allow HTTP from specific IP
sudo ufw allow from 192.168.1.100 to any port 80
```

### Allow Docker Container (Port 8080)

```bash
# Allow Docker container access
sudo ufw allow 8080/tcp

# Check status
sudo ufw status
```

### Allow Samba (Port 445)

```bash
# Allow Samba file sharing
sudo ufw allow 445/tcp

# OR allow full Samba suite
sudo ufw allow samba
```

---

## Testing Rules

### Testing HTTP Deny Rule

```bash
# Deny HTTP
sudo ufw deny http

# Test from host machine
curl http://192.168.x.x
# Expected: Connection timeout or refused

# Re-allow HTTP
sudo ufw allow http

# Test again
curl http://192.168.x.x
# Expected: Successful connection
```

### Testing SSH Deny Rule

```bash
# Deny SSH
sudo ufw deny ssh

# Test from host machine
ssh username@192.168.x.x
# Expected: Connection timeout

# ⚠️ WARNING: Ensure console access before denying SSH!

# Re-allow SSH
sudo ufw allow ssh

# Test again
ssh username@192.168.x.x
# Expected: Successful connection
```

---

## Rule Management

### View Rules

```bash
# Basic status
sudo ufw status

# Detailed status
sudo ufw status verbose

# Numbered list (for deletion)
sudo ufw status numbered
```

### Delete Rules

```bash
# Delete by number
sudo ufw status numbered
sudo ufw delete [number]

# Delete by rule specification
sudo ufw delete allow 80/tcp
sudo ufw delete deny ssh
```

### Reset UFW

```bash
# Reset all rules to default
sudo ufw reset

# Confirm reset
# Then reconfigure as needed
```

---

## Advanced UFW Rules

### Port Ranges

```bash
# Allow port range
sudo ufw allow 3000:3999/tcp
sudo ufw allow 3000:3999/udp
```

### Specific Protocols

```bash
# Allow TCP only
sudo ufw allow 80/tcp

# Allow UDP only
sudo ufw allow 53/udp

# Allow both TCP and UDP
sudo ufw allow 80
```

### IP Address Specific Rules

```bash
# Allow all traffic from specific IP
sudo ufw allow from 192.168.1.100

# Deny all traffic from specific IP
sudo ufw deny from 192.168.1.200

# Allow specific port from specific IP
sudo ufw allow from 192.168.1.100 to any port 22 proto tcp
```

### Subnet Rules

```bash
# Allow entire subnet
sudo ufw allow from 192.168.1.0/24

# Allow specific port from subnet
sudo ufw allow from 192.168.1.0/24 to any port 80
```

### Interface Specific Rules

```bash
# Allow on specific interface
sudo ufw allow in on eth0 to any port 80

# Allow from specific interface
sudo ufw allow in on eth0 from 192.168.1.0/24
```

---

## Common UFW Commands Reference

```bash
# Enable UFW
sudo ufw enable

# Disable UFW
sudo ufw disable

# Reload UFW
sudo ufw reload

# Reset UFW
sudo ufw reset

# Show status
sudo ufw status

# Show numbered rules
sudo ufw status numbered

# Show verbose status
sudo ufw status verbose

# Allow service
sudo ufw allow <service>

# Deny service
sudo ufw deny <service>

# Delete rule
sudo ufw delete <rule>

# Set default policy
sudo ufw default <allow|deny|reject> <incoming|outgoing|routed>
```

---

## UFW Logs

### Enable Logging

```bash
# Enable UFW logging
sudo ufw logging on

# Set log level (low, medium, high, full)
sudo ufw logging medium
```

### View Logs

```bash
# View UFW logs
sudo tail -f /var/log/ufw.log

# View recent blocked connections
sudo grep BLOCK /var/log/ufw.log | tail -20

# View recent allowed connections
sudo grep ALLOW /var/log/ufw.log | tail -20
```

---

## Current Active Rules

```bash
Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       Anywhere
80/tcp                     ALLOW       Anywhere
8080/tcp                   ALLOW       Anywhere
445/tcp                    ALLOW       Anywhere
22/tcp (v6)                ALLOW       Anywhere (v6)
80/tcp (v6)                ALLOW       Anywhere (v6)
8080/tcp (v6)              ALLOW       Anywhere (v6)
445/tcp (v6)               ALLOW       Anywhere (v6)
```

---

## UFW Application Profiles

### List Available Profiles

```bash
# List application profiles
sudo ufw app list
```

### Common Profiles

```bash
# Apache
sudo ufw allow 'Apache'
sudo ufw allow 'Apache Full'
sudo ufw allow 'Apache Secure'

# OpenSSH
sudo ufw allow 'OpenSSH'

# Samba
sudo ufw allow 'Samba'
```

### Create Custom Profile

```bash
# Create profile file
sudo nano /etc/ufw/applications.d/myapp

# Example content:
[MyApp]
title=My Application
description=My custom application
ports=8080/tcp
```

---

## Troubleshooting UFW

### UFW Not Blocking Traffic

```bash
# Check if UFW is enabled
sudo ufw status

# Check iptables rules
sudo iptables -L -n

# Reload UFW
sudo ufw reload
```

### Service Still Accessible After Deny

```bash
# Verify rule is active
sudo ufw status numbered

# Delete and recreate rule
sudo ufw delete deny 80/tcp
sudo ufw deny 80/tcp

# Reload UFW
sudo ufw reload
```

### UFW Conflicts with Docker

```bash
# Docker bypasses UFW by default
# Edit Docker daemon config
sudo nano /etc/docker/daemon.json

# Add:
{
  "iptables": false
}

# Restart Docker
sudo systemctl restart docker
```

---

## Security Best Practices

1. **Default Deny Policy**: Always deny incoming by default
2. **Least Privilege**: Only open required ports
3. **IP Whitelisting**: Restrict SSH to known IPs when possible
4. **Regular Audits**: Review rules periodically
5. **Enable Logging**: Monitor firewall activity
6. **Rate Limiting**: Use UFW rate limiting for SSH
7. **IPv6**: Configure IPv6 rules if enabled

### Rate Limiting Example

```bash
# Limit SSH connection attempts
sudo ufw limit ssh
# This allows max 6 connections per 30 seconds from same IP
```

---

## UFW vs iptables

**UFW Advantages:**
- Simpler syntax
- User-friendly
- Good for basic firewall needs
- Application profiles

**iptables Advantages:**
- More granular control
- Advanced packet filtering
- Complex rule sets
- Industry standard

**Recommendation**: Use UFW for simplicity, iptables for advanced scenarios

---

## References

- UFW Manual: `man ufw`
- Ubuntu UFW Documentation: https://help.ubuntu.com/community/UFW
- DigitalOcean UFW Guide: https://www.digitalocean.com/community/tutorials/ufw-essentials-common-firewall-rules-and-commands

---

**Last Updated:** October 2025  
**Author:** Rafael Valentim Ribeiro