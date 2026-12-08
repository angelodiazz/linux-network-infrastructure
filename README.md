# Linux Network Infrastructure

A multi-VM Linux infrastructure project integrating DNS, web services, secure networking, and system administration.

## Overview

Deployment and integration of distributed Linux systems within a controlled virtual environment.

The infrastructure provides domain-name resolution, static and dynamic web hosting, encrypted communication, administrative access control, and service recovery.

## Network Architecture

```mermaid
flowchart TD
    Z[ZeroTier Virtual Network]
    Z --- D[DNS Server]
    Z --- W[Web Server]
    Z --- C1[Client 1]
    Z --- C2[Client 2]
    W --- A[Apache HTTP Server]
    W --- P[PHP-FPM]
    A --- S[Static Websites]
    P --- B[Dynamic Applications]
```

## Technologies

| Technology | Purpose |
|---|---|
| RHEL 10 | Linux operating environment |
| ZeroTier | Virtual networking |
| DNS | Domain-name resolution |
| Apache | Web hosting |
| PHP-FPM | Dynamic application processing |
| TLS / HTTPS | Encrypted communication |
| SELinux | Mandatory access control |
| firewalld | Network traffic management |
| SSH | Remote administration |
| Bash | System administration |

## Features

- Four-VM network infrastructure
- Domain-based service access
- Apache name-based virtual hosts
- Static and dynamic web applications
- HTTPS and TLS configuration
- Authentication and IP-based access restrictions
- Linux filesystem permissions and SELinux
- Network connectivity and service verification
- HTTP diagnostics and log analysis
- Backup and recovery procedures

## Engineering Value

Integration of networking, operating systems, web services, and security controls into a functional infrastructure environment.

Its architecture emphasizes secure service delivery, system reliability, troubleshooting, and recovery from controlled failures.

## Documentation

| Document | Description |
|---|---|
| [Network Topology](docs/network-topology.md) | Network architecture and system responsibilities |
| [Deployment](docs/deployment.md) | Infrastructure and service configuration |
| [Security](docs/security.md) | Network and application security controls |
| [Verification and Recovery](docs/verification-and-recovery.md) | Testing, troubleshooting, and recovery procedures |

## Educational Context

- University: Florida Gulf Coast University
- Course: COP 3350 — Systems Administration & Programming
- Semester: Fall 2026
- Project Type: Academic Group Project
