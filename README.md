# Windows 11 Endpoint Administration Project

## 📌 Project Overview

Configured and verified a Windows 11 virtual machine for **local account provisioning, UAC policy, static IP addressing, mirrored storage, file permissions, network sharing, and file backup**.

🚀 **Key Highlights:**

- Built a **Windows Configuration Designer provisioning package** configured to create a local administrator account
- Configured **Local Security Policy** so administrator elevation prompts require consent on the secure desktop
- Created a **two-way mirror Storage Spaces volume** and secured it with **NTFS and SMB share permissions**
- Set a **static IPv4 address** with PowerShell and turned on **File History** for the mirrored volume

---

## 🔧 What I Built

- Created a Windows 11 virtual machine in VMware Workstation and added two virtual NVMe disks for storage testing.
- Built a Windows Configuration Designer provisioning package (`EthanAdminPackage`) configured to create a local administrator account.
- Configured Local Security Policy so administrator elevation prompts require consent on the secure desktop, and verified the dimmed UAC prompt.
- Pinned the Microsoft News app to Start and exported the Start layout with `Export-StartLayout`.
- Set a static IPv4 address (192.168.168.101/24) with PowerShell `New-NetIPAddress` and verified it with `Get-NetAdapter` and `ipconfig`.
- Created a Storage Spaces pool and a two-way mirror storage space, formatted NTFS and mounted as drive E:.
- Created a `File Share` folder on the mirrored volume and set NTFS permissions: Authenticated Users read-only, Administrators full control.
- Shared the folder over SMB with Everyone set to Read and Administrators set to Full Control.
- Turned on File History for the mirrored volume and set saved versions to be kept for one month.

---

## 🛠 Tools Used

✔ **Windows 11 & VMware Workstation** - Virtual machine environment  
✔ **Windows Configuration Designer** - Provisioning package  
✔ **Local Security Policy** - UAC configuration  
✔ **PowerShell** - Static IP configuration and verification  
✔ **Storage Spaces** - Two-way mirror storage  
✔ **NTFS & SMB share permissions** - Folder and network access control  
✔ **File History** - File backup configuration

---

## 📸 Screenshot Evidence

> 💾 **[Download Screenshots PDF](Docs/windows-11-endpoint-administration-project-screenshots.pdf)**

The PDF shows the virtual machine setup, provisioning package configuration, UAC policy settings, Start layout export, static IP configuration, storage pool and mirrored space creation, NTFS and share permissions, and File History settings.

---

## ✅ Skills Demonstrated

✅ Windows 11 administration  
✅ Provisioning packages and local account setup  
✅ Local security policy and UAC configuration  
✅ PowerShell network configuration  
✅ Storage Spaces and resiliency (two-way mirror)  
✅ NTFS and SMB share permissions  
✅ File History configuration  
✅ Virtual machine configuration  
✅ Technical documentation
