# Atlas Technologies Infrastructure

A simulated enterprise IT infrastructure built using **Windows Server 2022**, **Windows 11**, and **VirtualBox**. This repository serves as my personal infrastructure playground, where I build, test, break, and document enterprise Windows technologies through hands-on labs.

## Project Overview

The goal of this repository is to develop practical experience with enterprise Windows infrastructure by deploying, configuring, troubleshooting, and documenting real-world administration scenarios in a virtual lab environment.

## Current Infrastructure Labs

### Active Directory & Windows Server

* Installed and configured Windows Server 2022.
* Deployed Active Directory Domain Services (AD DS).
* Created the `atlas.local` domain.
* Joined a Windows 11 client (`ATLAS-PC01`) to the domain.
* Created Organizational Units (OUs):

  * IT
  * HR
  * Finance
  * Operations
* Created and managed domain user accounts.
* Verified multi-user domain sign-in.

### Core Network Services

* Installed and configured DNS.
* Installed and configured DHCP.
* Created and tested DHCP scopes.
* Verified client IP assignment and name resolution.

### Group Policy Management

Implemented multiple Group Policy Objects (GPOs), including:

* Control Panel restrictions
* Company wallpaper deployment
* Desktop share visibility policy

### File Services

* Configured SMB file sharing.
* Verified client access from domain-joined computers.

### Windows Storage Technologies

* Built a Storage Spaces Two-Way Mirror and verified redundancy during a single disk failure.
* Created a Dynamic Disk RAID 1 (Mirrored Volume).
* Simulated a hot-pluggable disk failure in VirtualBox.
* Verified **Failed Redundancy** while maintaining data accessibility.
* Explored RAID mirror rebuilding and recovery procedures.

## Technologies Used

* Windows Server 2022
* Windows 11
* VirtualBox
* Active Directory Domain Services (AD DS)
* Organizational Units (OUs)
* Group Policy Management (GPO)
* DNS
* DHCP
* SMB File Sharing
* Storage Spaces
* Dynamic Disk RAID 1
* Git
* GitHub

## Skills Practiced

* Active Directory deployment
* Domain administration
* Organizational Unit design
* User and group management
* Group Policy configuration
* DNS configuration
* DHCP scope management
* Windows client domain joining
* SMB file sharing
* Storage redundancy implementation
* RAID 1 recovery and troubleshooting
* Virtual machine administration

## Ongoing Development

This repository is continuously updated as I explore additional enterprise infrastructure technologies, test new configurations, troubleshoot failures, and document what I learn along the way.
