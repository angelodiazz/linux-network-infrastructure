# Infrastructure Deployment

## Environment

- Red Hat Enterprise Linux 10
- Virtual machines
- ZeroTier virtual networking

## Network Configuration

The virtual machines communicate through a shared
ZeroTier network, enabling distributed infrastructure
deployment and remote administration.

## DNS Services

The DNS server provides hostname resolution for
internal network services and web applications.

## Web Services

The web server uses Apache and PHP-FPM to provide:

- Name-based virtual hosts
- Static website hosting
- Dynamic PHP applications
- HTTPS communication
- Restricted administrative directories

## Service Management

Linux system administration tools are used to manage
service availability, filesystem permissions,
network connectivity, and configuration validation.

## Deployment Objective

The infrastructure demonstrates how independent
Linux systems can integrate into a functional
networked service environment.
