# Windows Server 2025 Installation

This document covers the initial setup of my Windows Server 2025 lab environment using Oracle VirtualBox.

The goal of this stage was to get a working Windows Server installation that I can use for the rest of the lab, including Active Directory, DNS, DHCP, Group Policy, PowerShell, monitoring, and other system administration exercises.

## 1. Windows Server 2025 ISO

For this lab, I used the Windows Server 2025 Evaluation ISO provided by Microsoft.

The ISO was downloaded from the official Microsoft Evaluation Center:

https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025

![Windows Server 2025 ISO](../images/download.png)

I used the evaluation version because this lab is intended for learning and testing purposes.

---

## 2. Creating the Virtual Machine

I created the virtual machine using **Oracle VirtualBox**.

For the operating system configuration, I selected:

- **Type:** Microsoft Windows
- **Version:** Windows Server 2025 (64-bit)

![Windows Server 2025 OS Version](../images/os-version.png)

### Memory

I assigned the virtual machine:

- **Base Memory:** 4096 MB (4 GB)

![Virtual Machine Base Memory](../images/memory.png)

This gives the server enough memory for the basic Windows Server features and the initial administration exercises in the lab.

---

## 3. Windows Server Edition

During the Windows Server installation, I selected:

**Windows Server 2025 Datacenter Evaluation (Desktop Experience)**

![Windows Server 2025 Edition](../images/os-edition.png)

I chose the **Desktop Experience** installation because I want to work with the graphical Windows Server tools while learning the fundamentals of server administration.

The GUI will also make it easier to work with tools such as:

- Server Manager
- Computer Management
- Event Viewer
- Performance Monitor
- Active Directory management tools
- Windows Admin Center

---

## 4. Installing Windows Server

After configuring the virtual machine, I started it and booted from the Windows Server 2025 installation ISO.

I followed the Windows Server setup wizard and completed the installation.

The installation included:

1. Starting the Windows Server setup.
2. Selecting the Windows Server 2025 edition.
3. Accepting the license terms.
4. Selecting the virtual hard disk for installation.
5. Allowing Windows Server to install.
6. Setting the Administrator password.
7. Completing the initial Windows Server setup.

After the installation finished, the server successfully booted into the Windows Server desktop.

---

## 5. Initial Windows Server Environment

After successfully installing Windows Server 2025, the server boots into the Desktop Experience environment.

![Windows Server Environment](../images/environment.png)

This is the starting point for the rest of the lab.

At this stage, the server is installed but has not yet been configured for the services that will be used later in the lab.

---

## 6. Next Steps

The next stage of the lab is to configure the basic networking and begin working with Windows Server management tools.

Planned configurations include:

- IP addressing
- Server roles and features
- Computer Management and MMC
- Windows Admin Center
- Active Directory Domain Services
- DNS
- DHCP
- PowerShell
- Group Policy
- File sharing and drive mapping
- Remote Desktop Services
- Server monitoring and maintenance
- Backup and recovery
- Azure-related exercises

The installation phase is now complete, and the server is ready for configuration.