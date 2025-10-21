# SSH Configuration Notes

## Overview

This document contains notes and configurations for the OpenSSH server (`sshd`) implemented on the Ubuntu Server VM.

---

## SSH Configuration File Location

```
/etc/ssh/sshd_config
```

---

## Basic Configuration Used

```bash
# Port Configuration
Port 22                          # Default SSH port

# Authentication Settings
PermitRootLogin no               # Disabled root login for security
PasswordAuthentication yes       # Password authentication enabled
PubkeyAuthentication yes         # SSH key authentication enabled
ChallengeResponseAuthentication no

# Security Settings
MaxAuthTries 3                   # Limit login attempts
LoginGraceTime 60                # Time allowed for authentication
StrictModes yes                  # Check file permissions

# Session Settings
X11Forwarding no                 # X11 forwarding disabled (not needed)
PrintMotd yes                    # Display message of the day
TCPKeepAlive yes                 # Keep TCP connection alive
ClientAliveInterval 300          # Send keepalive every 5 minutes
ClientAliveCountMax 2            # Disconnect after 2 failed keepalives

# Subsystem
Subsystem sftp /usr/lib/openssh/sftp-server
```

---

## Installation Commands

```bash
# Install OpenSSH Server
sudo apt update
sudo apt install openssh-server -y

# Check SSH service status
sudo systemctl status sshd

# Enable SSH to start on boot
sudo systemctl enable sshd

# Start SSH service
sudo systemctl start sshd
```

---

## Connection Commands

### From Host Machine (macOS)

```bash
# Basic SSH connection
ssh username@192.168.x.x

# SSH with specific port
ssh -p 22 username@192.168.x.x

# SSH with verbose output (debugging)
ssh -v username@192.168.x.x
```

---

## Testing SSH Configuration

```bash
# Test configuration file for syntax errors
sudo sshd -t

# Restart SSH service after changes
sudo systemctl restart sshd

# View SSH service logs
sudo journalctl -u sshd -f
```

---

## Security Hardening Recommendations

### 1. Change Default Port

```bash
# Edit sshd_config
sudo nano /etc/ssh/sshd_config

# Change port number
Port 2222

# Update firewall
sudo ufw allow 2222/tcp
sudo ufw delete allow 22/tcp

# Restart SSH
sudo systemctl restart sshd
```

### 2. Disable Password Authentication (Use SSH Keys)

```bash
# After setting up SSH keys
PasswordAuthentication no
PubkeyAuthentication yes
```

### 3. Limit User Access

```bash
# Allow only specific users
AllowUsers username1 username2

# Or allow specific groups
AllowGroups sshusers
```

### 4. Disable Empty Passwords

```bash
PermitEmptyPasswords no
```

### 5. Use Protocol 2 Only

```bash
Protocol 2
```

---

## SSH Key-Based Authentication Setup

### On Client (Host Machine)

```bash
# Generate SSH key pair (Ed25519 - recommended)
ssh-keygen -t ed25519 -C "your_email@example.com"

# OR RSA (4096 bits)
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# Copy public key to server
ssh-copy-id username@192.168.x.x

# Connect using key
ssh username@192.168.x.x
```

### On Server

```bash
# Verify authorized_keys
cat ~/.ssh/authorized_keys

# Set correct permissions
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

---

## Troubleshooting

### Connection Refused

```bash
# Check if SSH is running
sudo systemctl status sshd

# Check if port 22 is listening
sudo netstat -tuln | grep 22

# Check firewall rules
sudo ufw status
```

### Permission Denied

```bash
# Check SSH logs
sudo tail -f /var/log/auth.log

# Verify user exists
id username

# Check sshd_config for user restrictions
grep -i allowusers /etc/ssh/sshd_config
```

### Connection Timeout

```bash
# Check firewall blocking
sudo ufw status

# Check iptables
sudo iptables -L INPUT

# Test from server to itself
ssh localhost
```

---

## SSH Logs Location

```bash
# Authentication logs
/var/log/auth.log

# View recent SSH connections
sudo grep sshd /var/log/auth.log | tail -20

# View failed login attempts
sudo grep "Failed password" /var/log/auth.log
```

---

## Monitoring SSH Activity

```bash
# Show current SSH sessions
who

# Show detailed session information
w

# Show last logins
last

# Show failed login attempts
lastb
```

---

## SSH Service Management

```bash
# Start SSH
sudo systemctl start sshd

# Stop SSH
sudo systemctl stop sshd

# Restart SSH
sudo systemctl restart sshd

# Enable on boot
sudo systemctl enable sshd