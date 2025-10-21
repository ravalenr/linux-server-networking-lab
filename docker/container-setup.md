# Docker Container Setup Documentation

## Overview

This document provides detailed instructions for setting up and deploying the Dockerized Apache web server for the Dublin City College website.

---

## Prerequisites

- Ubuntu Server 24.04 LTS
- Docker installed
- Root or sudo access
- Basic understanding of Docker concepts

---

## Docker Installation

```bash
# Update package index
sudo apt update

# Install required packages
sudo apt install -y ca-certificates curl gnupg lsb-release

# Add Docker's official GPG key
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Set up Docker repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Verify installation
sudo docker --version

# Test Docker
sudo docker run hello-world
```

---

## Project Structure

```
docker/
├── Dockerfile
├── index.html
└── container-setup.md
```

---

## Building the Docker Image

### Step 1: Create Project Directory

```bash
# Create directory
mkdir -p ~/dcc-web-docker
cd ~/dcc-web-docker
```

### Step 2: Create Dockerfile

```bash
# Create Dockerfile
nano Dockerfile
```

**Dockerfile Content:**
```dockerfile
FROM ubuntu:latest

LABEL maintainer="raphahribs@icloud.com"
LABEL description="Dockerized Apache web server for Dublin City College"
LABEL version="1.0"

RUN apt-get update && \
    apt-get install -y apache2 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

COPY index.html /var/www/html/

EXPOSE 80

CMD ["apache2ctl", "-D", "FOREGROUND"]
```

### Step 3: Create index.html

```bash
# Create index.html
nano index.html
```

**index.html Content:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Dublin City College - Website Under Construction</title>
</head>
<body>
<h1>Dublin City College - Website Under Construction</h1>
<p>Name: Rafael Valentim Ribeiro</p>
<p>Student Number: 2025129</p>
</body>
</html>
```

### Step 4: Build Docker Image

```bash
# Build image with tag
sudo docker build -t dcc-web:latest .

# Verify image was created
sudo docker images
```

**Expected Output:**
```
REPOSITORY   TAG       IMAGE ID       CREATED         SIZE
dcc-web      latest    abc123def456   10 seconds ago  250MB
```

---

## Running the Container

### Basic Container Run

```bash
# Run container in detached mode
sudo docker run -d -p 8080:80 --name dcc-web-container dcc-web:latest

# Verify container is running
sudo docker ps
```

**Command Breakdown:**
- `-d`: Detached mode (runs in background)
- `-p 8080:80`: Map host port 8080 to container port 80
- `--name dcc-web-container`: Give container a name
- `dcc-web:latest`: Image to use

### Alternative Run Options

```bash
# Run with custom name
sudo docker run -d -p 8080:80 --name my-web-server dcc-web:latest

# Run with restart policy
sudo docker run -d -p 8080:80 --restart=always --name dcc-web-container dcc-web:latest

# Run with resource limits
sudo docker run -d -p 8080:80 --memory="256m" --cpus="0.5" --name dcc-web-container dcc-web:latest
```

---

## Testing the Container

### Test from Server

```bash
# Test using curl
curl http://localhost:8080

# Expected output: HTML content
```

### Test from Host Machine

```bash
# Open browser and navigate to:
http://192.168.x.x:8080

# Expected: Dublin City College webpage
```

### Test from Web Client VM

```bash
# Using lynx
lynx http://192.168.x.x:8080

# Using curl
curl http://192.168.x.x:8080
```

---

## Container Management

### View Running Containers

```bash
# List running containers
sudo docker ps

# List all containers (including stopped)
sudo docker ps -a
```

### Stop Container

```bash
# Stop by name
sudo docker stop dcc-web-container

# Stop by ID
sudo docker stop abc123def456
```

### Start Container

```bash
# Start stopped container
sudo docker start dcc-web-container
```

### Restart Container

```bash
# Restart container
sudo docker restart dcc-web-container
```

### Remove Container

```bash
# Remove stopped container
sudo docker rm dcc-web-container

# Force remove running container
sudo docker rm -f dcc-web-container
```

---

## Container Logs

```bash
# View container logs
sudo docker logs dcc-web-container

# Follow logs in real-time
sudo docker logs -f dcc-web-container

# View last 50 lines
sudo docker logs --tail 50 dcc-web-container

# View logs with timestamps
sudo docker logs -t dcc-web-container
```

---

## Execute Commands in Container

```bash
# Open bash shell in container
sudo docker exec -it dcc-web-container /bin/bash

# Run single command
sudo docker exec dcc-web-container ls /var/www/html

# Check Apache status
sudo docker exec dcc-web-container service apache2 status
```

---

## Image Management

### List Images

```bash
# List all images
sudo docker images

# List images with details
sudo docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}"
```

### Remove Images

```bash
# Remove image
sudo docker rmi dcc-web:latest

# Force remove image
sudo docker rmi -f dcc-web:latest

# Remove all unused images
sudo docker image prune
```

### Tag Images

```bash
# Tag image with new name
sudo docker tag dcc-web:latest dcc-web:v1.0

# Tag for registry
sudo docker tag dcc-web:latest myregistry.com/dcc-web:latest
```

---

## Docker Networking

### View Networks

```bash
# List Docker networks
sudo docker network ls
```

### Container Network Inspection

```bash
# Inspect container network
sudo docker inspect dcc-web-container | grep IPAddress

# View all network settings
sudo docker inspect dcc-web-container
```

---

## Firewall Configuration for Docker

### Allow Docker Port

```bash
# Allow port 8080 through UFW
sudo ufw allow 8080/tcp

# Verify rule
sudo ufw status
```

---

## Dockerfile Best Practices

1. **Use specific base image versions**
   ```dockerfile
   FROM ubuntu:22.04
   ```

2. **Minimize layers**
   ```dockerfile
   RUN apt-get update && apt-get install -y \
       apache2 \
       vim && \
       apt-get clean
   ```

3. **Use .dockerignore**
   ```
   .git
   .gitignore
   README.md
   ```

4. **Don't run as root (when possible)**
   ```dockerfile
   USER www-data
   ```

5. **Use COPY instead of ADD**
   ```dockerfile
   COPY index.html /var/www/html/
   ```

---

## Troubleshooting

### Container Won't Start

```bash
# Check logs
sudo docker logs dcc-web-container

# Check if port is already in use
sudo netstat -tuln | grep 8080

# Try different port
sudo docker run -d -p 9090:80 --name dcc-web-container dcc-web:latest
```

### Can't Access Container from Host

```bash
# Check if container is running
sudo docker ps

# Check container logs
sudo docker logs dcc-web-container

# Check firewall rules
sudo ufw status

# Test from server itself
curl http://localhost:8080
```

### Apache Not Starting

```bash
# Check Apache configuration
sudo docker exec dcc-web-container apache2ctl configtest

# View Apache error logs
sudo docker exec dcc-web-container cat /var/log/apache2/error.log
```

### Permission Issues

```bash
# Check file permissions in container
sudo docker exec dcc-web-container ls -la /var/www/html/

# Fix permissions if needed
sudo docker exec dcc-web-container chown -R www-data:www-data /var/www/html/
```

---

## Docker Cleanup

```bash
# Remove all stopped containers
sudo docker container prune

# Remove all unused images
sudo docker image prune

# Remove all unused volumes
sudo docker volume prune

# Remove everything unused
sudo docker system prune

# Nuclear option (remove EVERYTHING)
sudo docker system prune -a --volumes
```

---

## Docker Compose (Optional Enhancement)

### Create docker-compose.yml

```yaml
version: '3.8'

services:
  web:
    build: .
    container_name: dcc-web-container
    ports:
      - "8080:80"
    restart: always
    volumes:
      - ./index.html:/var/www/html/index.html:ro
```

### Using Docker Compose

```bash
# Start services
sudo docker-compose up -d

# Stop services
sudo docker-compose down

# View logs
sudo docker-compose logs -f

# Rebuild and start
sudo docker-compose up -d --build
```

---

## Security Considerations

### Run Container as Non-Root

```dockerfile
# Add to Dockerfile
RUN useradd -r -u 1000 -g www-data webuser
USER webuser
```

### Limit Container Resources

```bash
# Limit CPU and memory
sudo docker run -d \
  --memory="256m" \
  --cpus="0.5" \
  -p 8080:80 \
  --name dcc-web-container \
  dcc-web:latest
```

### Use Read-Only Filesystem

```bash
# Mount filesystem as read-only
sudo docker run -d \
  --read-only \
  --tmpfs /tmp \
  -p 8080:80 \
  --name dcc-web-container \
  dcc-web:latest
```

---

## Monitoring Container Performance

```bash
# View container resource usage
sudo docker stats dcc-web-container

# View all containers resource usage
sudo docker stats

# Get container details
sudo docker inspect dcc-web-container
```

---

## Backing Up Container Data

```bash
# Export container to tar file
sudo docker export dcc-web-container > dcc-web-backup.tar

# Save image to tar file
sudo docker save dcc-web:latest > dcc-web-image.tar

# Load image from tar
sudo docker load < dcc-web-image.tar
```

---

## Updating the Container

### Method 1: Rebuild Image

```bash
# Update index.html
nano index.html

# Rebuild image
sudo docker build -t dcc-web:latest .

# Stop old container
sudo docker stop dcc-web-container
sudo docker rm dcc-web-container

# Start new container
sudo docker run -d -p 8080:80 --name dcc-web-container dcc-web:latest
```

### Method 2: Volume Mount (Development)

```bash
# Run with volume mount (changes reflect immediately)
sudo docker run -d \
  -p 8080:80 \
  -v $(pwd)/index.html:/var/www/html/index.html \
  --name dcc-web-container \
  dcc-web:latest
```

---

## Container vs VM Comparison

| Feature | Container (Docker) | Virtual Machine |
|---------|-------------------|-----------------|
| **Startup Time** | Seconds | Minutes |
| **Size** | MBs | GBs |
| **Performance** | Near-native | Overhead |
| **Isolation** | Process-level | Hardware-level |
| **OS** | Shared kernel | Full OS |
| **Resource Usage** | Lightweight | Heavy |
| **Portability** | High | Medium |

---

## Common Docker Commands Reference

```bash
# Images
docker images              # List images
docker build -t name .     # Build image
docker rmi image           # Remove image
docker pull image          # Download image

# Containers
docker ps                  # List running containers
docker ps -a               # List all containers
docker run                 # Create and start container
docker start container     # Start stopped container
docker stop container      # Stop running container
docker restart container   # Restart container
docker rm container        # Remove container
docker logs container      # View logs
docker exec -it container  # Execute command

# System
docker system df           # Show disk usage
docker system prune        # Clean up
docker version             # Show version
docker info                # Show info
```

---

## Next Steps / Enhancements

1. **Add SSL/TLS**: Configure HTTPS with Let's Encrypt
2. **Multi-stage builds**: Optimize image size
3. **Health checks**: Add container health monitoring
4. **CI/CD**: Automate build and deployment
5. **Orchestration**: Use Kubernetes for scaling
6. **Monitoring**: Add Prometheus/Grafana
7. **Logging**: Centralized logging with ELK stack

---

## References

- Docker Documentation: https://docs.docker.com/
- Docker Hub: https://hub.docker.com/
- Docker Best Practices: https://docs.docker.com/develop/dev-best-practices/
- Apache in Docker: https://hub.docker.com/_/httpd

---

**Last Updated:** October 2025  
**Author:** Rafael Valentim Ribeiro  
**Project:** Linux Server Networking - Docker Container Implementation