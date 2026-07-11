# Active Directory Home Lab

## Overview

This project demonstrates the deployment and administration of a Windows Server Active Directory environment in Oracle VirtualBox. The lab was built to develop hands-on experience with core system administration tasks commonly performed by IT Support and Help Desk professionals.

---

## Project Goals

- Deploy Windows Server in a virtual environment
- Configure Active Directory Domain Services (AD DS)
- Create and manage Organizational Units (OUs)
- Create and manage user accounts
- Create Security Groups
- Simulate a real-world password reset request
- Gain practical experience with enterprise Windows administration

---

## Lab Environment

| Component | Technology |
|-----------|------------|
| Host Operating System | Windows 11 |
| Virtualization | Oracle VirtualBox |
| Server Operating System | Windows Server 2022 |
| Directory Service | Active Directory Domain Services |

---

# Lab Walkthrough

## 1. Installed Windows Server

Installed Windows Server in VirtualBox and completed the initial server configuration.

<img width="1915" height="1025" alt="Screenshot (1)" src="https://github.com/user-attachments/assets/bd27891e-5735-4afa-a0d2-176086ca3015" />
<img width="1920" height="1080" alt="Screenshot (2)" src="https://github.com/user-attachments/assets/91b43102-f07a-47a0-bd9f-5a20ec4ff1cb" />
<img width="1920" height="1080" alt="Screenshot (4)" src="https://github.com/user-attachments/assets/287f22b7-4449-45c1-bf4c-d38aa42a3325" />


## 2. Configured Active Directory

Installed the Active Directory Domain Services role and promoted the server to a Domain Controller by creating a new domain.
<img width="960" height="540" alt="Screenshot 2026-07-10 164124" src="https://github.com/user-attachments/assets/7880313b-9d2d-47da-b2c3-c03067fac637" />



---

## 3. Created Organizational Units

Created Organizational Units (OUs) to organize users and simplify administration.

Example OUs:

- USA
- Europe
- Asia

<img width="65" height="67" alt="Screenshot 2026-07-10 174523" src="https://github.com/user-attachments/assets/b4d2465e-e3b7-4617-bd19-4a0bb15324e8" />
<img width="960" height="540" alt="Screenshot 2026-07-10 202005" src="https://github.com/user-attachments/assets/c0578348-1c4e-4095-93ea-f3b212e9d7e3" />

---

## 4. Created Security Groups

Created security groups to demonstrate role-based access management.

Example Groups:

- IT Admins
- HR
- Sales



---

## 5. Created User Accounts

Created user accounts and assigned them to the appropriate Organizational Units and Security Groups.

<img width="960" height="540" alt="Screenshot 2026-07-10 210447" src="https://github.com/user-attachments/assets/f5892a02-9471-4c24-95b6-421bdd1cff3c" />


---

## 6. Simulated a Password Reset

Simulated a common Help Desk support request by resetting a user's password using Active Directory Users and Computers.

Actions performed:

- Located the user account
- Reset the password
- Configured the account to require a password change at the next logon

<img width="960" height="540" alt="Screenshot 2026-07-10 212012" src="https://github.com/user-attachments/assets/2c1f26e8-e1e8-4869-ad02-978ccec143b1" />


---

# Skills Demonstrated

- Windows Server Administration
- Active Directory
- Active Directory Users and Computers (ADUC)
- Organizational Unit Management
- Security Group Administration
- User Account Management
- Password Resets
- Virtualization with Oracle VirtualBox

---

# What I Learned

This project strengthened my understanding of how Windows domains are managed in enterprise environments. I gained practical experience creating and organizing Active Directory objects, administering users and groups, and performing common Tier 1 support tasks such as password resets.

---

# Future Improvements

Planned additions to this lab include:

- Join Windows 11 clients to the domain
- Configure DNS
- Configure DHCP
- Create Group Policy Objects (GPOs)
- Configure shared folders and NTFS permissions
- Automate user creation with PowerShell
- Deploy a second Domain Controller
- Explore Microsoft Entra ID and hybrid identity concepts

