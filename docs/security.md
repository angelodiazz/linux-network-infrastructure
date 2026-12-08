# Infrastructure Security

## Security Objectives

The infrastructure integrates multiple security
controls to protect network communication,
web services, and administrative resources.

## Implemented Controls

| Control | Purpose |
|---|---|
| HTTPS and TLS | Encrypted web communication |
| SELinux | Mandatory access control |
| firewalld | Network traffic management |
| Filesystem permissions | Resource access restrictions |
| HTTP Basic Authentication | Administrative authentication |
| IP-based restrictions | Limit administrative access |
| ZeroTier | Private virtual networking |

## Web Server Security

Apache virtual hosts support secure web access
through HTTPS and restricted administrative
directories.

Administrative resources are protected through
authentication and client-based access restrictions.

## Security Verification

Authorized access and unauthorized access were
evaluated using HTTP responses and server logs.

The environment demonstrates layered security
through network, operating system, and
application-level controls.
