# Windows Storage Technologies

A hands-on Windows 11 Pro virtualization project exploring two software-based storage redundancy technologies using VirtualBox. This repository documents the configuration process, testing, troubleshooting, and recovery procedures for both implementations.

---

## Project Overview

The purpose of this project is to understand how Windows protects data against single-disk failures using two different approaches:

* **Storage Spaces (Two-Way Mirror)** — Modern software-defined storage.
* **Dynamic Disk RAID 1 (Mirrored Volume)** — Traditional Windows software RAID.

Both labs include practical testing, observations, and troubleshooting notes collected during the implementation process.

---

## Technologies Used

| Component          | Technology               |
| ------------------ | ------------------------ |
| Operating System   | Windows 11 Pro           |
| Virtualization     | VirtualBox 7.2.12        |
| Storage Management | Disk Management          |
| Modern Storage     | Storage Spaces           |
| RAID Type          | RAID 1 (Mirrored Volume) |

---

## Repository Structure

```text
Windows-Storage-Technologies/
├── README.md
├── Storage-Spaces-Two-Way-Mirror/
│   ├── notes.md
│   └── screenshots/
└── Dynamic-Disk-RAID1/
    ├── notes.md
    └── screenshots/
```

---

## Included Labs

### Storage Spaces (Two-Way Mirror)

A modern Windows storage implementation that creates a mirrored storage space from a storage pool.

**Highlights**

* Created a Storage Pool
* Configured a Two-Way Mirror
* Verified data remained accessible after one disk was removed
* Observed **Reduced Resiliency** during disk failure

**Location:** `Storage-Spaces-Two-Way-Mirror/`

---

### Dynamic Disk RAID 1

A traditional Windows software RAID implementation using Dynamic Disks and a Mirrored Volume.

**Highlights**

* Initialized and converted disks to Dynamic
* Created a Mirrored Volume
* Simulated a hot-pluggable disk failure in VirtualBox
* Verified data remained accessible during **Failed Redundancy**
* Explored RAID recovery and mirror rebuilding

**Location:** `Dynamic-Disk-RAID1/`

---

## What I Learned

Through these labs, I learned:

* The differences between Storage Spaces and Dynamic Disk RAID 1.
* How Windows manages mirrored storage during disk failures.
* Why VirtualBox's **Hot-pluggable** setting affects Dynamic Disk behavior.
* How mirrored volumes are rebuilt after a failed disk returns.
* The distinction between redundancy and backup.

---

## Status

**Completed** — Both storage redundancy implementations were successfully configured, tested, and documented.
