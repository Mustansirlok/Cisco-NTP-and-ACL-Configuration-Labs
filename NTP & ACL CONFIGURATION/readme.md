# Cisco Network Services and Security Labs

## Project Overview

This repository contains Cisco Packet Tracer labs focused on enterprise network services and security implementation using Cisco IOS technologies.

The projects demonstrate practical configuration and verification of:

- NTP (Network Time Protocol)
- ACLs (Access Control Lists)

These labs simulate real-world enterprise networking scenarios involving network time synchronization, traffic filtering, and access control policies.

---

# Included Labs

## 1. NTP Network Time Synchronization Lab

### Description

This lab demonstrates the implementation of NTP (Network Time Protocol) to synchronize time between Cisco routers and an NTP server across the network.

### Technologies and Concepts Used

- Cisco Packet Tracer
- NTP Server Configuration
- Cisco IOS CLI
- Network Time Synchronization
- Router Configuration
- Network Verification and Troubleshooting

### Features

- NTP server configuration
- Router synchronization with NTP server
- Clock synchronization verification
- Network-wide time consistency
- NTP status and association verification

### Verification Commands Used

```bash
show running-config
show ntp status
show ntp associations
show clock
```

### Project Structure

```text
NTP-Network-Time-Synchronization/

├── ntp-lab.pkt
├── topology.png

└── screenshots/
    ├── topology.png
    ├── ntp-config.png
    ├── show-ntp-status.png
    ├── ntp-associations.png
    └── show-clock.png
```

---

## 2. ACL Security Implementation Lab

### Description

This lab demonstrates the implementation of Access Control Lists (ACLs) to restrict unauthorized access and enforce security policies between client devices and protected network resources.

The project simulates an enterprise security scenario where specific hosts are denied access to protected servers while authorized devices maintain connectivity.

### Technologies and Concepts Used

- Cisco Packet Tracer
- Standard and Extended ACLs
- Cisco IOS CLI
- Traffic Filtering
- Network Security
- Router Configuration
- Access Policy Enforcement

### Features

- ACL creation and configuration
- Traffic filtering and access control
- Interface-based ACL application
- Restricted server access
- Allowed and denied connectivity testing
- Security policy enforcement

### Verification Commands Used

```bash
show running-config
show access-lists
show ip interface
ping [destination-ip]
```

### Project Structure

```text
ACL-Security-Implementation/

├── acl-security-lab.pkt
├── topology.png

└── screenshots/
    ├── topology.png
    ├── acl-config.png
    ├── show-access-lists.png
    ├── acl-interface-verification.png
    ├── access-denied-test.png
    └── access-allowed-test.png
```

---

# Skills Demonstrated

- Cisco IOS configuration
- Network services implementation
- NTP synchronization
- Access Control List configuration
- Traffic filtering and security enforcement
- Router and switch configuration
- Enterprise networking concepts
- Network troubleshooting and verification

---

# Technologies Used

- Cisco Packet Tracer
- Cisco IOS CLI
- NTP
- ACLs
- Routing and Switching
- Enterprise Networking

---

# Author

Mustansir Lokhandwala
