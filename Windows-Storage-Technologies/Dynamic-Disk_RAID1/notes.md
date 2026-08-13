# Dynamic Disk RAID 1 — Lab Notes

## Objective

Create a traditional Windows RAID 1 Mirrored Volume using Dynamic Disks and verify that data survives a single disk failure.

## Key Concepts

* Dynamic Disk
* Mirrored Volume
* Failed Redundancy
* Hot-pluggable
* Plex

## What I Did

1. Initialized two disks.
2. Converted both disks to Dynamic.
3. Created a New Mirrored Volume.
4. Formatted it as NTFS.
5. Copied test files.
6. Enabled **Hot-pluggable** in VirtualBox.
7. Removed one disk while the VM was running.
8. Verified the RAID volume remained accessible.

## Observation

After removing one disk:

* The removed disk became **Missing**.
* The RAID volume showed **Failed Redundancy**.
* The drive remained accessible.

## Recovery Learned

When the disk returned, Windows marked it as **Foreign**.

The rebuild process is:

1. Remove the missing mirror.
2. The surviving disk becomes a Simple Volume.
3. Ensure the returned disk is Dynamic.
4. Add Mirror.
5. Wait for synchronization.

## Troubleshooting Discovery

Initially, removing a VDI caused the entire volume to fail.

The cause was that **Hot-pluggable** was disabled in VirtualBox. Enabling it allowed Windows to simulate a real SATA hot-swap and produce the expected RAID 1 behavior.
