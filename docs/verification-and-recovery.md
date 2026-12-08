# Verification and Recovery

## Verification Strategy

Infrastructure functionality was evaluated through
network connectivity, service availability,
configuration validation, and access-control testing.

## Verification Areas

| Component | Verification |
|---|---|
| Network | Virtual-machine connectivity |
| DNS | Hostname resolution |
| Apache | Virtual host configuration |
| PHP-FPM | Dynamic application processing |
| HTTPS | Secure web communication |
| Access control | Authorized and restricted requests |
| Logging | Access and error log inspection |

## HTTP Verification

Successful website requests returned HTTP 200
responses, while restricted administrative
requests returned HTTP 403 responses.

## Backup and Recovery

The recovery procedure involved:

1. Backing up website files and configurations.
2. Simulating file loss.
3. Restoring the deleted website resource.
4. Restoring the appropriate SELinux context.
5. Verifying service functionality.

## Engineering Value

These procedures demonstrate infrastructure
troubleshooting, service reliability, access-control
validation, and recovery from controlled failures.
