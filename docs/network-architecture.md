# Network Architecture Documentation

## Overview

This document describes the network architecture implemented for the virtualized Linux server environment project. The setup consists of two Ubuntu Server virtual machines configured with various network services.

---

## Network Topology

```
                    ┌─────────────────────────────┐
                    │   Host Machine (macOS)      │
                    │                             │
                    │  • Chrome/Safari Browser    │
                    │  • Wireshark                │
                    │  • Terminal (SSH Client)    │
                    │  • Finder (SMB Client)      │
                    └──────────────┬──────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │   Bridged Network Adapter   │
                    │   (192.168.x.0/24)          │
                    └──────────────┬──────────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    │                             │
         ┌──────────▼─────────┐       ┌──────────▼─────────┐
         │  web-server-129    │       │  web-client-129    │
         │  (Ubuntu Server)   │       │  (Ubuntu Server)   │
         │                    │       │                    │
         │  IP: 192.168.x.x   │◄─────►│  IP: 192.168.x.x   │
         │                    │       │                    │
         │  Services:         │       │  Services:         │
         │  • Apache:80       │       │  • Lynx Browser    │
         │  • SSH:22          │       │                    │
         │  • Docker:8080     │       │                    │
         │  • Samba:445       │       │                    │
         │  • UFW Firewall    │       │                    │
         └────────────────────┘       └────────────────────┘
```

---

## Network Configuration Details

### Host Machine
- **Operating System:** macOS
- **Role:** Client for accessing server services
- **Network Interface:** Bridged Adapter
- **Tools Installed:**
  - Web Browser (Chrome/Safari)
  - Wireshark (packet analysis)
  - Terminal (SSH client)
  - Finder (SMB/Samba client)

### web-server-129 (Primary Server)
- **Operating System:** Ubuntu Server 24.04 LTS
- **Hostname:** web-server-129
- **IP Address:** Dynamically assigned via DHCP (Bridged mode)
- **Network Adapter:** Bridged Adapter (connects to physical network)
- **Services Running:**
  - Apache Web Server (Port 80)
  - OpenSSH Server (Port 22)
  - Docker Container (Port 8080)
  - Samba File Server (Port 445)
  
**Firewall Configuration:**
- UFW enabled
- Selective port access control
- Default deny incoming, allow outgoing

### web-client-129 (Test Client)
- **Operating System:** Ubuntu Server 24.04 LTS
- **Hostname:** web-client-129
- **IP Address:** Dynamically assigned via DHCP (Bridged mode)
- **Network Adapter:** Bridged Adapter
- **Primary Function:** Test client for server connectivity
- **Tools Installed:**
  - Lynx (text-based web browser)
  - SSH client
  - Standard network utilities (ping, traceroute, netstat)

---

## Network Adapter Configuration

### VirtualBox Network Settings

**Bridged Adapter Configuration:**
- **Adapter Type:** Bridged Adapter
- **Promiscuous Mode:** Deny
- **Cable Connected:** Yes
- **Reason for Bridged:** macOS VirtualBox does not support Host-Only adapter. Bridged networking provides the same functionality, allowing VMs to communicate with each other and the host machine.

**Benefits of Bridged Mode:**
- VMs appear as separate devices on the physical network
- Direct connectivity between host and VMs
- VMs can communicate with each other
- Accessible from other devices on the network (if needed)

---

## IP Addressing Scheme

| Device          | IP Address      | Subnet Mask   | Gateway        |
|-----------------|-----------------|---------------|----------------|
| Host Machine    | 192.168.x.x     | 255.255.255.0 | 192.168.x.1    |
| web-server-129  | 192.168.x.x     | 255.255.255.0 | 192.168.x.1    |
| web-client-129  | 192.168.x.x     | 255.255.255.0 | 192.168.x.1    |

*Note: Actual IP addresses assigned via DHCP on the physical network*

---

## Network Services & Ports

### web-server-129

| Service | Protocol | Port | Purpose | Status |
|---------|----------|------|---------|--------|
| Apache Web Server | HTTP | 80 | Hosting Dublin City College website | Active |
| OpenSSH | SSH | 22 | Secure remote administration | Active |
| Docker Container | HTTP | 8080 | Containerized web application | Active |
| Samba | SMB/CIFS | 445 | Cross-platform file sharing | Active |

### Firewall Rules

**UFW Configuration:**
- Default incoming: Deny
- Default outgoing: Allow
- Allowed ports: 22 (SSH), 80 (HTTP), 8080 (Docker)
- Status: Active

---

## Connectivity Tests Performed

### 1. Host → web-server-129
```bash
# From macOS terminal
ping 192.168.x.x
# Result: Successful - 0% packet loss
```

### 2. Host → web-client-129
```bash
ping 192.168.x.x
# Result: Successful - 0% packet loss
```

### 3. web-server-129 → web-client-129
```bash
# From web-server-129
ping 192.168.x.x
# Result: Successful - 0% packet loss
```

### 4. web-client-129 → web-server-129
```bash
# From web-client-129
ping 192.168.x.x
# Result: Successful - 0% packet loss
```

---

## Network Traffic Flow

### HTTP Request Flow (Port 80)
1. **Client Request:** Host browser → web-server-129:80
2. **Server Processing:** Apache processes request
3. **Response:** web-server-129:80 → Host browser
4. **Protocol:** HTTP (unencrypted)

### SSH Connection Flow (Port 22)
1. **Client Request:** Host SSH client → web-server-129:22
2. **Handshake:** TCP three-way handshake (SYN, SYN-ACK, ACK)
3. **Encryption:** SSH key exchange and encryption negotiation
4. **Session:** Encrypted communication channel established
5. **Protocol:** SSH (encrypted)

### Docker Container Access (Port 8080)
1. **Client Request:** Host browser → web-server-129:8080
2. **Port Mapping:** VirtualBox forwards 8080 to container port 80
3. **Container Processing:** Apache inside container processes request
4. **Response:** Container → Host browser

---

## Network Security Measures

### 1. Firewall (UFW)
- Enabled on web-server-129
- Selective port opening
- Default deny policy

### 2. SSH Encryption
- All remote access encrypted
- Password authentication
- Optional: SSH key-based authentication

### 3. Service Isolation
- Each service runs on dedicated port
- Docker provides containerization
- Minimal services running

### 4. Network Segmentation
- Virtual machines isolated from host filesystem
- Bridged adapter provides network separation

---

## Network Troubleshooting Tools Used

### Diagnostic Commands
```bash
# Check network interfaces
ip addr show
ifconfig

# Test connectivity
ping <target_ip>
traceroute <target_ip>

# Check open ports
netstat -tuln
ss -tuln

# DNS resolution
nslookup <hostname>
dig <hostname>

# Check routing table
ip route show
route -n
```

### Wireshark Packet Capture
- **ICMP Traffic:** Captured ping requests/replies
- **TCP Handshake:** Analyzed SYN, SYN-ACK, ACK packets
- **SSH Encryption:** Verified encrypted payload
- **HTTP Traffic:** Analyzed unencrypted web requests

---

## Performance Considerations

### Latency
- Host ↔ VM latency: < 1ms (local network)
- VM ↔ VM latency: < 1ms (same host)

### Bandwidth
- Bridged adapter: Limited by host network interface (typically 1 Gbps)
- No bandwidth restrictions applied

### Resource Allocation
- **web-server-129:** 2GB RAM, 2 CPU cores
- **web-client-129:** 1GB RAM, 1 CPU core

---

## Network Documentation Best Practices

### Configuration Management
- All network configurations documented
- IP addresses tracked in inventory
- Service ports documented
- Firewall rules version controlled

### Change Management
- Network changes logged
- Testing performed before production deployment
- Rollback procedures documented

---

## Future Network Enhancements

1. **Static IP Assignment:** Configure static IPs for more predictable addressing
2. **VPN Setup:** Implement OpenVPN for secure remote access
3. **Load Balancing:** Add nginx as reverse proxy
4. **Monitoring:** Implement Prometheus/Grafana for network metrics
5. **VLAN Segmentation:** Separate management and production networks
6. **IPv6 Support:** Enable dual-stack IPv4/IPv6

---

## References

- VirtualBox Networking Documentation
- Ubuntu Server Network Configuration Guide
- TCP/IP Protocol Suite Documentation
- Wireshark Network Analysis Guide

---

**Last Updated:** October 2025  
**Author:** Rafael Valentim Ribeiro  
**Project:** Linux Server & Networking Infrastructure Lab