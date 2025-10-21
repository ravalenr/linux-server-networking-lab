# Linux Server & Networking Infrastructure Project

**Virtualized Linux Network Environment with Web Server, SSH, Security Configuration & Containerization**

## Project Overview

Comprehensive hands-on project configuring Ubuntu servers in a virtualized environment, implementing network protocols, establishing secure SSH connections, managing firewall rules (UFW & iptables), and deploying containerized applications using Docker.

**Duration:** February - October 2025  
**Environment:** Ubuntu Server 24.04, Oracle VirtualBox, Bridged Networking  
**Institution:** CCT College Dublin - Networking & Virtualization Module  
**Grade:** Submitted October 2025

---

## Project Objectives

- Configure and manage virtual Linux network infrastructure
- Implement Apache web server for client-server architecture
- Establish secure SSH remote access with encryption
- Configure network security using UFW and iptables firewalls
- Set up Samba file server for cross-platform file sharing
- Deploy containerized web application using Docker
- Analyze network traffic using Wireshark (ICMP, TCP/IP handshake)
- Demonstrate system recovery and security hardening techniques

---

## Technologies & Tools Used

**Operating Systems:**
- Ubuntu Server 24.04 LTS
- macOS (Host System)

**Virtualization:**
- Oracle VirtualBox
- Bridged Network Adapter Configuration

**Network Services:**
- Apache2 Web Server
- OpenSSH Server
- Samba File Server (SMB Protocol)

**Security Tools:**
- UFW (Uncomplicated Firewall)
- iptables
- Network traffic encryption (SSH)

**Containerization:**
- Docker
- Dockerfile configuration
- Apache container deployment

**Network Analysis:**
- Wireshark (ICMP, TCP/IP packet capture)
- ping, traceroute, netstat diagnostic tools

**Additional Tools:**
- Lynx (text-based web browser)
- GRUB bootloader (password recovery)

---

## Project Structure

```
linux-server-networking-lab/
├── README.md
├── docs/
│   ├── full-project-report.pdf
│   ├── network-architecture.md
│   └── security-configuration.md
├── configs/
│   ├── apache2/
│   │   └── index.html
│   ├── ssh/
│   │   └── sshd_config_notes.md
│   ├── firewall/
│   │   ├── ufw-rules.md
│   │   └── iptables-rules.md
│   └── samba/
│       └── smb.conf
├── docker/
│   ├── Dockerfile
│   └── container-setup.md
└── screenshots/
    ├── network-topology.png
    ├── wireshark-captures/
    ├── ssh-connection.png
    └── firewall-testing.png
```

---

## 🔧 Key Implementations

### 1. **Virtual Network Setup & Connectivity**

**Objective:** Configure two Ubuntu Server VMs (web-server-129 and web-client-129) with network connectivity

**Implementation:**
- Configured bridged network adapters in VirtualBox
- Assigned static IP addresses to both VMs
- Verified connectivity using ping tests between:
  - Server ↔ Client
  - Server ↔ Host machine
  - Client ↔ Host machine

**Network Topology:**
```
Host Machine (macOS)
    ↓ [Bridged Network]
    ├── web-server-129 (192.168.x.x)
    │   ├── Apache Web Server (Port 80)
    │   ├── SSH Server (Port 22)
    │   └── Docker Container (Port 8080)
    └── web-client-129 (192.168.x.x)
        └── Lynx Browser
```

**Skills Demonstrated:**
- Network configuration and IP addressing
- Virtual machine networking
- Network troubleshooting and connectivity testing

---

### 2. **Apache Web Server Configuration**

**Objective:** Set up Apache web server to host a custom website for Dublin City College

**Implementation:**
- Installed Apache2 on Ubuntu Server: `sudo apt install apache2`
- Enabled Apache service: `sudo systemctl enable apache2`
- Modified `/var/www/html/index.html` to display custom "Website Under Construction" page
- Tested accessibility from:
  - Client VM using Lynx browser
  - Host machine using Chrome/Safari

**Key Commands:**
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install apache2
sudo systemctl start apache2
sudo systemctl enable apache2
sudo nano /var/www/html/index.html
```

**Skills Demonstrated:**
- Linux package management (apt)
- Web server installation and configuration
- Service management (systemctl)
- HTML file editing using nano

---

### 3. **SSH Remote Access & Security**

**Objective:** Configure secure remote server access using OpenSSH

**Implementation:**
- Installed OpenSSH server: `sudo apt install openssh-server`
- Enabled SSH service for remote administration
- Tested SSH connections from host machine:
  ```bash
  ssh username@192.168.x.x
  ```
- Captured encrypted SSH traffic using Wireshark
- Demonstrated secure authentication and encrypted communication

**Security Considerations:**
- SSH provides encrypted communication (vs. unencrypted Telnet)
- All packets encrypted, preventing credential interception
- Wireshark capture shows encrypted payload vs. plaintext HTTP

**Skills Demonstrated:**
- SSH server configuration
- Secure remote administration
- Understanding of encryption protocols
- Security best practices for server access

---

### 4. **Firewall Configuration (UFW)**

**Objective:** Implement network security using Ubuntu's Uncomplicated Firewall

**Implementation:**

**Denying HTTP Access (Port 80):**
```bash
sudo ufw enable
sudo ufw deny http
sudo ufw status
```
**Result:** Web server inaccessible from host browser

**Allowing HTTP Access:**
```bash
sudo ufw allow http
sudo ufw status
```
**Result:** Web server accessible again

**Denying SSH Access (Port 22):**
```bash
sudo ufw deny ssh
```
**Result:** SSH connection attempts timeout

**Allowing SSH Access:**
```bash
sudo ufw allow ssh
```
**Result:** SSH connections successful

**Skills Demonstrated:**
- Firewall rule configuration
- Port-based access control
- Security policy implementation
- Service availability testing

---

### 5. **Advanced Firewall Configuration (iptables)**

**Objective:** Implement granular firewall rules using iptables

**Implementation:**
- Configured iptables rules to block/allow specific ports
- Tested SSH and HTTP access with custom firewall policies
- Demonstrated lower-level firewall management vs. UFW

**Sample iptables Rules:**
```bash
# Block SSH
sudo iptables -A INPUT -p tcp --dport 22 -j DROP

# Allow HTTP
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT

# Save rules
sudo iptables-save > /etc/iptables/rules.v4
```

**Skills Demonstrated:**
- Advanced Linux firewall configuration
- Network packet filtering
- iptables syntax and rule chains
- Security hardening

---

### 6. **Samba File Server Configuration**

**Objective:** Enable cross-platform file sharing between Linux server and macOS/Windows clients

**Implementation:**
- Installed Samba: `sudo apt install samba`
- Created shared directory: `/home/samba-folder`
- Configured `/etc/samba/smb.conf` with share settings
- Set permissions: `chmod 0770 /home/samba-folder`
- Added Samba user: `sudo smbpasswd -a username`
- Tested access from macOS Finder: `smb://192.168.x.x/samba-folder`

**smb.conf Configuration:**
```ini
[samba-folder]
path = /home/samba-folder
browseable = yes
read only = no
valid users = username
create mask = 0760
directory mask = 0770
```

**Skills Demonstrated:**
- SMB/CIFS protocol configuration
- File server setup and management
- Cross-platform network file sharing
- Permission and access control

---

### 7. **Network Traffic Analysis (Wireshark)**

**Objective:** Capture and analyze network protocols

**ICMP Traffic Capture:**
- Captured ping packets between host and VM
- Analyzed ICMP echo request/reply packets
- Verified network connectivity at packet level

**TCP Three-Way Handshake Capture:**
- Captured SYN, SYN-ACK, ACK packets
- Demonstrated TCP connection establishment
- Analyzed sequence and acknowledgment numbers

**SSH Encrypted Traffic:**
- Captured SSH session packets
- Demonstrated encryption in action
- Compared encrypted SSH vs. plaintext HTTP traffic

**Skills Demonstrated:**
- Network protocol analysis
- Packet capture and inspection
- Understanding TCP/IP stack
- ICMP, TCP, SSH protocol knowledge

---

### 8. **Hostname Management**

**Objective:** Configure persistent server hostnames

**Implementation:**
- Changed hostnames using `hostnamectl`:
  ```bash
  sudo hostnamectl set-hostname web-server-129
  sudo hostnamectl set-hostname web-client-129
  ```
- Modified `/etc/hosts` file for persistent configuration
- Verified hostname persistence after reboot

**Skills Demonstrated:**
- Linux system configuration
- Hostname management
- System administration best practices

---

### 9. **Docker Containerization**

**Objective:** Deploy containerized web application using Docker

**Implementation:**

**Dockerfile:**
```dockerfile
FROM ubuntu:latest
RUN apt-get update && apt-get install -y apache2
COPY index.html /var/www/html/
EXPOSE 80
CMD ["apache2ctl", "-D", "FOREGROUND"]
```

**Build and Run:**
```bash
sudo docker build -t dcc-web:latest .
sudo docker run -d -p 8080:80 dcc-web:latest
```

**Testing:**
- Verified container running: `sudo docker ps`
- Tested from host browser: `http://192.168.x.x:8080`
- Successfully served custom HTML page

**Skills Demonstrated:**
- Docker installation and configuration
- Dockerfile creation
- Container image building
- Port mapping and container deployment
- Understanding of containerization vs. virtualization

---

### 10. **System Recovery Challenge**

**Objective:** Recover access to system with forgotten password

**Implementation:**
- Accessed GRUB bootloader during boot
- Modified boot parameters to drop into root shell
- Reset user password using `passwd` command
- Successfully regained system access

**Security Implications:**
- Demonstrated importance of physical security
- Highlighted need for GRUB password protection
- Showed system recovery methodology

**Skills Demonstrated:**
- GRUB bootloader manipulation
- Password recovery procedures
- Understanding of boot process
- Security awareness

---

## Network Architecture

```
┌─────────────────────────────────────────────────┐
│           Host Machine (macOS)                  │
│  ┌──────────────────────────────────────────┐   │
│  │     Chrome Browser                       │   │
│  │     Wireshark (Packet Capture)           │   │
│  │     Terminal (SSH Client)                │   │
│  │     Finder (Samba Client)                │   │
│  └──────────────────────────────────────────┘   │
└────────────────┬────────────────────────────────┘
                 │ Bridged Network
        ┌────────┴────────┐
        │                 │
┌───────▼────────┐ ┌─────▼──────────┐
│ web-server-129 │ │ web-client-129 │
│                │ │                │
│ • Apache:80    │ │ • Lynx Browser │
│ • SSH:22       │ │                │
│ • Docker:8080  │ │                │
│ • Samba:445    │ │                │
│ • UFW/iptables │ │                │
└────────────────┘ └────────────────┘
```

---

## Security Measures Implemented

1. **SSH Encryption:** All remote access encrypted
2. **UFW Firewall:** Port-based access control
3. **iptables Rules:** Advanced packet filtering
4. **Samba Authentication:** User-based file access
5. **Service Hardening:** Minimal services running
6. **Regular Updates:** System packages kept current

---

## Skills Demonstrated

### Technical Skills
- Linux system administration (Ubuntu Server)
- Virtual machine configuration and management
- Network protocol implementation (TCP/IP, SSH, HTTP, SMB)
- Web server installation and configuration (Apache)
- Firewall configuration and security hardening (UFW, iptables)
- Network troubleshooting and diagnostics
- Container technology (Docker)
- Packet analysis (Wireshark)

### Problem-Solving Skills
- Systematic network troubleshooting
- Security vulnerability identification
- Configuration debugging
- System recovery procedures

## Documentation Skills
- Technical report writing
- Network diagram creation
- Configuration documentation
- Step-by-step implementation guides

---

## Learning Outcomes

- Gained practical experience with Linux server administration
- Understood networking fundamentals and security principles
- Developed troubleshooting methodology for network issues
- Applied best practices for SSH and firewall configuration
- Learned containerization concepts with Docker
- Demonstrated ability to work with cross-platform technologies

---

## Future Enhancements

- Implement HTTPS with SSL/TLS certificates
- Configure advanced SSH key-based authentication
- Set up automated backups with rsync
- Deploy multi-container applications with Docker Compose
- Implement monitoring with Prometheus/Grafana
- Configure load balancing with nginx
- Set up VPN server for secure remote access

---

## References

- Ubuntu Server Documentation: https://ubuntu.com/server/docs
- Apache HTTP Server Documentation: https://httpd.apache.org/docs/
- OpenSSH Documentation: https://www.openssh.com/manual.html
- Docker Documentation: https://docs.docker.com/
- Wireshark User Guide: https://www.wireshark.org/docs/
- Red Hat System Administration Guide

---

## Contact

**Rafael Valentim Ribeiro**  
Student Number: 2025129  
Email: raphahribs@icloud.com  
LinkedIn: https://www.linkedin.com/in/raphahribs/  
GitHub: https://github.com/ravalenr

---

## License

This project was created for educational purposes as part of the Networking & Virtualization module at CCT College Dublin.

---

**Note:** Full project report with detailed screenshots and step-by-step implementation guide available in `/docs/full-project-report.pdf`
