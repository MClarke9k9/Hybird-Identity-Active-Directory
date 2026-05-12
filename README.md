# Hybrid Identity Project

## Project Overview

This project demonstrates a hybrid identity environment using:

* Active Directory Domain Services (AD DS)
* Microsoft Entra ID
* Microsoft Entra Connect Sync
* Microsoft Intune
* Microsoft 365
* Group Policy
* PowerShell automation

The lab simulates a real-world enterprise environment where on-premises Active Directory integrates with cloud identity and device management.

---

# Project Goals

This lab demonstrates the following skills:

* Deploying and managing Active Directory
* Creating Organizational Units (OUs)
* Managing users and security groups
* Configuring Group Policy Objects (GPOs)
* Synchronizing on-premises identities to Microsoft Entra ID
* Configuring Hybrid Azure AD Join
* Implementing Multi-Factor Authentication (MFA)
* Creating Conditional Access policies
* Managing Windows devices with Intune
* Automating administrative tasks using PowerShell

---

# Recommended Environment

## Host Machine Requirements

Recommended:

* 16 GB RAM minimum
* 32 GB RAM preferred
* 150+ GB free storage

---

# Software Requirements

## Virtualization Platform

Choose one:

* VirtualBox
* VMware Workstation
* Hyper-V

## Operating Systems

### Domain Controller

* Windows Server 2022 Evaluation

### Client Machine

* Windows 11 Evaluation

---

# Cloud Requirements

## Microsoft 365 Developer Tenant

Create a free Microsoft 365 Developer tenant.

This provides:

* Microsoft Entra ID
* Exchange Online
* Teams
* SharePoint
* Intune access

---

# Lab Architecture

## Virtual Machines

### VM1 - Domain Controller

Hostname:

DC01

Roles:

* Active Directory Domain Services
* DNS Server
* Group Policy Management

Suggested IP:

192.168.10.10

---

### VM2 - Windows Client

Hostname:

CLIENT01

Suggested IP:

192.168.10.20

Joined to:

corp.local

---

# Network Configuration

| Device   | IP Address    | Role              |
| -------- | ------------- | ----------------- |
| DC01     | 192.168.10.10 | Domain Controller |
| CLIENT01 | 192.168.10.20 | Windows Client    |
| Gateway  | 192.168.10.1  | Router            |

---

# Active Directory Structure

## Domain

corp.local

---

## Organizational Units

* Finance
* HR
* IT
* Sales
* Workstations
* Servers
* Security Groups

---

# Users and Groups

## Example Users

| User   | Department |
| ------ | ---------- |
| jsmith | IT         |
| mjones | HR         |
| rwhite | Finance    |
| tlee   | Sales      |

---

# Group Policy Configuration

## Planned GPOs

### Security Policies

* Password complexity
* Account lockout threshold
* Screen lock timeout
* Windows Defender settings

### User Policies

* Desktop wallpaper
* Drive mapping
* Disable Control Panel access
* Disable USB storage

---

# Microsoft Entra ID Integration

## Planned Configuration

* Install Microsoft Entra Connect
* Configure Password Hash Synchronization
* Enable Hybrid Azure AD Join
* Verify synchronized users
* Configure Self-Service Password Reset

---

# Conditional Access Policies

## Planned Policies

### MFA Policy

Require MFA for:

* Admin accounts
* External access
* Cloud applications

### Location-Based Restrictions

* Block risky sign-ins
* Allow trusted locations

---

# Intune Device Management

## Planned Tasks

* Enroll Windows device
* Configure compliance policies
* Deploy security settings
* Configure BitLocker
* Push applications

---

<!-- # PowerShell Automation

## Planned Scripts

### User Provisioning Script

Automates:

* User creation
* Group assignment
* OU placement
* Password configuration

### Disable Inactive Users Script

Automates:

* Detection of inactive accounts
* Disable stale users
* Export reports

### Reporting Script

Exports:

* User inventory
* Group membership
* Password expiration status

---

# Repository Structure

```text
Hybrid-Identity-Lab/
│
├── README.md
├── diagrams/
├── screenshots/
├── powershell/
├── terraform/
├── docs/
└── intune/
```
 -->

