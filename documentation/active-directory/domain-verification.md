# Practical 01 — Active Directory Domain Verification

## Objective

Verify that Active Directory Domain Services is accessible and that the Windows Server virtual machine is registered as a domain controller.

## Lab Environment

| Component | Configuration |
|---|---|
| Server | SHOZI-DC01 |
| Operating System | Windows Server 2022 |
| Domain | corp.shozi-tech.test |
| Management Tool | Active Directory Users and Computers |
| Virtualisation | Oracle VirtualBox |

## Procedure

1. Logged into the Windows Server virtual machine.
2. Opened Server Manager.
3. Navigated to Tools.
4. Opened Active Directory Users and Computers.
5. Located the `corp.shozi-tech.test` domain.
6. Expanded the domain structure.
7. Opened the Domain Controllers container.
8. Confirmed that `SHOZI-DC01` was listed.

## Verification

The `corp.shozi-tech.test` domain was visible in Active Directory Users and Computers.

The Domain Controllers container displayed `SHOZI-DC01`.

This verifies that the domain is accessible through the management console and that the server is registered as a domain controller.

## Technical Concepts

- **Active Directory:** A directory service used to manage users, computers, groups and resources in a Windows domain.
- **Domain:** A logical administrative boundary containing directory objects.
- **Domain Controller:** A server providing Active Directory authentication and directory services.
- **Active Directory Users and Computers:** A graphical tool for managing directory objects.

## Evidence

Screenshot: `documentation/screenshots/01-active-directory-domain-verification.png`

## Status

Completed — initial domain and domain controller visibility verified through Active Directory Users and Computers.

