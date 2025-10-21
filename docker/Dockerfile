# Dockerfile for Dublin City College Website
# This Dockerfile creates a containerized Apache web server

# Use Ubuntu as base image
FROM ubuntu:latest

# Metadata
LABEL maintainer="raphahribs@icloud.com"
LABEL description="Dockerized Apache web server for Dublin City College"
LABEL version="1.0"

# Update package lists and install Apache
RUN apt-get update && \
    apt-get install -y apache2 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Copy custom HTML file to Apache document root
COPY index.html /var/www/html/

# Expose port 80 for HTTP traffic
EXPOSE 80

# Set Apache to run in foreground (required for Docker)
CMD ["apache2ctl", "-D", "FOREGROUND"]