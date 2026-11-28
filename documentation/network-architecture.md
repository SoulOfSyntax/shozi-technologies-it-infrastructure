
# Shozi Technologies — Network Architecture

## 1. Overview

This document describes the proposed network architecture for Shozi Technologies, a simulated South African company with 30 employees across four departments.

The network is designed to provide reliable connectivity, centralised management, secure resource access and room for future expansion.

## 2. Network Components

| Component | Purpose |
|---|---|
| Router | Connects the company network to the internet |
| Network Switch | Connects employee computers and servers |
| Windows Server | Provides centralised user and device management |
| Active Directory | Manages employee accounts and authentication |
| DNS | Resolves internal computer and server names |
| DHCP | Assigns IP addresses to network devices |
| File Server | Stores shared departmental documents |
| Workstations | Allow employees to access company resources |

## 3. Department Structure

The company has four departments:

- Administration — 5 employees
- Finance — 5 employees
- IT Support — 5 employees
- Operations — 15 employees

Each department will have access to the resources required for its responsibilities.

## 4. Proposed Network Addressing

The initial proposed internal network is:

- Network: 192.168.10.0/24
- Subnet mask: 255.255.255.0
- Default gateway: 192.168.10.1
- Windows Server: 192.168.10.10
- DHCP client range: 192.168.10.100–192.168.10.200

These are proposed addresses and will be validated during implementation.

## 5. Centralised Management

Windows Server will provide the foundation for centralised administration.

Active Directory will manage employee identities, while Group Policy will apply appropriate security and configuration settings.

DNS will support internal name resolution, and DHCP will manage automatic IP address allocation.

## 6. Departmental File Access

Each department will have a dedicated shared folder.

Access will be controlled through security groups and Windows file permissions.

Finance documents will be restricted to authorised employees.

## 7. Security Considerations

- Individual employee accounts.
- Strong password policies.
- Restricted administrator privileges.
- Department-based access permissions.
- Regular system updates.
- Appropriate backups and monitoring.

## 8. Implementation Plan

The proposed infrastructure will be implemented and tested progressively using virtual machines and network simulation tools.

Planned activities include:

1. Prepare the virtual lab environment.
2. Install and configure Windows Server.
3. Configure Active Directory Domain Services.
4. Create employee accounts and security groups.
5. Configure DNS and DHCP.
6. Configure departmental shared folders and permissions.
7. Test connectivity and access controls.

## 9. Current Status

**Status:** Initial network architecture proposed.

No production infrastructure has been deployed. Configuration and testing will be documented as the project progresses.
