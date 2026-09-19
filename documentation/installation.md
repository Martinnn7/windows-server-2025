# Windows Server 2025 Installation

This document covers the installation and initial setup of Windows Server 2025 in an Oracle VirtualBox virtual machine.

## 1. Windows Server 2025 ISO

For this lab, I used the official Microsoft Windows Server 2025 Evaluation ISO.

The ISO was downloaded from the Microsoft Evaluation Center:

https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025

![Windows Server 2025 ISO](image.png)

The evaluation version is used for this lab environment and is intended for testing and learning purposes.

---

## 2. Virtual Machine Setup

I created the virtual machine using **Oracle VirtualBox**.

### Operating System

For the virtual machine's operating system configuration, I selected:

- **OS:** Microsoft Windows
- **Version:** Windows Server 2025 (64-bit)

![Windows Server 2025 OS Version](image-2.png)

### Memory

I configured the virtual machine with:

- **Base Memory:** 4096 MB (4 GB)

![Virtual Machine Base Memory](image-1.png)

The 4 GB allocation is sufficient for the initial lab environment and basic Windows Server administration tasks.

---

## 3. Windows Server Edition

During the Windows Server installation, I selected:

**Windows Server 2025 Datacenter Evaluation (Desktop Experience)**

![Windows Server 2025 Edition](image-3.png)

I selected **Desktop Experience** because it provides the graphical user interface (GUI), which is useful for learning Windows Server administration while becoming familiar with server management tools.

The Datacenter Evaluation edition also provides access to the Windows Server features needed for this lab.

---

## 4. Installation

After configuring the virtual machine, I started the VM and booted it using the Windows Server 2025 installation ISO.

I then proceeded through the Windows Server installation wizard and completed the initial setup, including:

- Selecting the Windows Server edition
- Accepting the Microsoft Software License Terms
- Selecting the installation disk
- Installing Windows Server
- Creating the Administrator account/password
- Completing the initial Windows Server configuration

Once the installation completed successfully, the server booted into the Windows Server environment.

---

## 5. Initial Server Environment

After successfully installing Windows Server 2025, the following desktop environment is displayed:

![Windows Server Environment](image-4.png)

This environment will be used as the foundation for the rest of the lab.

Future configurations will include:

- Static IP configuration
- Active Directory Domain Services (AD DS)
- DNS
- DHCP
- User and security group management
- Group Policy
- File sharing and NTFS permissions
- PowerShell administration
- Windows client domain joining

---

## 6. Installation Summary

| Configuration | Value |
|---|---|
| Operating System | Windows Server 2025 |
| Edition | Datacenter Evaluation |
| Installation Type | Desktop Experience |
| Hypervisor | Oracle VirtualBox |
| Memory | 4096 MB (4 GB) |
| Architecture | 64-bit |
| Purpose | SysAdmin Learning Lab |

The Windows Server 2025 virtual machine is now ready for the next stage of the lab: **Setting up IP addressing**.