# Storage Spaces (Two-Way Mirror) — Lab Notes

## Objective

Create a Two-Way Mirror using Windows Storage Spaces and verify that data remains accessible after one disk is removed.

## Key Concepts

* Storage Pool
* Two-Way Mirror
* Reduced Resiliency

## What I Did

1. Added two virtual disks in VirtualBox.
2. Created a Storage Pool.
3. Created a Two-Way Mirror.
4. Copied test files.
5. Removed one virtual disk.
6. Verified the files were still accessible.

## Observation

After removing one disk:

* The storage space remained mounted.
* Windows displayed **Reduced Resiliency**.
* My test files remained accessible.

## What I Learned

Storage Spaces is Microsoft's modern software-defined storage solution. It manages redundancy through a storage pool instead of relying on Dynamic Disks.
