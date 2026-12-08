
# Network Topology

## Overview

The infrastructure consists of four Linux virtual machines
connected through a ZeroTier virtual network.

## Architecture

```mermaid
flowchart TD
    Z[ZeroTier Network]
    Z --- D[DNS Server]
    Z --- W[Web Server]
    Z --- C1[Client 1]
    Z --- C2[Client 2]
    W --- A[Apache]
    W --- P[PHP-FPM]
```

## System Responsibilities

| System | Responsibility |
|---|---|
| DNS Server | Domain-name resolution |
| Web Server | Static and dynamic web hosting |
| Client 1 | Connectivity and authorized access testing |
| Client 2 | Connectivity and access restriction testing |

ZeroTier provides virtual network connectivity between
the distributed systems without requiring them to be
connected to the same physical local network.
