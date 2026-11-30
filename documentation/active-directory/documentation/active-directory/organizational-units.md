# Practical 02 — Creating Active Directory Organisational Units

## Objective
Create organisational units (OUs) to organise employees by department within the Shozi Technologies Active Directory domain.

## Lab Environment
- **Business:** Shozi Technologies (fictional simulated business)
- **Server:** SHOZI-DC01
- **Operating System:** Windows Server 2022
- **Domain:** corp.shozi-tech.test
- **Tool:** Active Directory Users and Computers

## Procedure
1. Open Server Manager.
2. Navigate to Tools → Active Directory Users and Computers.
3. Expand the `corp.shozi-tech.test` domain.
4. Right-click the domain and select New → Organizational Unit.
5. Enter the department name.
6. Leave "Protect container from accidental deletion" enabled.
7. Repeat for each department.

## OU Structure

The following four departmental OUs were created directly under the domain:

- Administration
- Finance
- IT Support
- Operations

## Verification
Confirmed that all four departmental organisational units appear under `corp.shozi-tech.test` in Active Directory Users and Computers.

## Technical Concepts
- **Organizational Unit (OU):** A container used to organise directory objects such as users, groups and computers.
- **Group Policy:** Policies can be linked to OUs to manage settings for users and computers within their scope.
- **Accidental deletion protection:** Helps prevent an OU from being deleted unintentionally.

## Status
Completed — Four departmental organisational units created and visible in Active Directory Users and Computers.

## Evidence
Screenshot: `screenshots/02-organizational-units.png`
