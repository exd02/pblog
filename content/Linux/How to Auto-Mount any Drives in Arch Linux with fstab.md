---
title: How to Auto-Mount any Drives in Arch Linux with fstab
---
This guide was created on Arch Linux (Omarchy) using the uwsm file manager, but the steps are applicable to other Linux distributions with minor adjustments, as fstab is a standard feature across most Linux systems.

## Compatible File Managers

This guide is for Linux users who want to automate disk mounting at boot, particularly those using Arch Linux or similar distributions with file managers that support fstab, such as uwsm, Dolphin (KDE), Thunar (XFCE), or PCManFM (LXDE/LXQt). Familiarity with terminal commands and basic system administration is assumed. As long as your file manager uses fstab, you can reproduce this guide by copying the mounting parameters shown in [[How to Auto-Mount any Drives in Arch Linux with fstab#2. Check current mount parameters|step 2]].

## Showing the problem
When your device boots, mounting a disk often requires a password to escalate privileges in the `uwsm` file manager:

![[Pasted image 20251008144244.png]]  
_`uwsm` file manager prompting for a password to mount the disk after boot._

To automate this process, configure the disk in [fstab](https://wiki.archlinux.org/title/Fstab%5D%5D) to define how partitions are mounted into the filesystem.

So, let's see how to solve this problem =) !
## 1. Mount your disk

Start by mounting your disk as shown in the first image.
## 2. Check current mount parameters

Inspect how `uwsm` mounts the disk to reuse its parameters and directory:
```sh
mount | grep '^/dev'
(I SHOWED ONLY THE DISK THAT I WANT TO EDIT FOR THE SAKE OF SIMPLICITY)

/dev/sda1 on /run/media/exd/hd1 type ntfs3 (rw,nosuid,nodev,relatime,uid=1000,gid=1000,iocharset=utf8,uhelper=udisks2)
```

> [!note] 
> Store this output, you will use the directory, file type, and parameters in [[How to Auto-Mount any Drives in Arch Linux with fstab#6. Edit fstab|step 6]].  

## 3. Unmount the disk

If unmounting fails, reboot the system:
```sh
sudo umount /run/media/exd/hd1
```

## 4. Create the mount directory

Use the same base path as in [[How to Auto-Mount any Drives in Arch Linux with fstab#2. Check current mount parameters|before]], but customize the drive name if desired:
```sh
sudo mkdir -p /run/media/exd/hd1
```

> [!warning]  
> Retain the directory style of your file manager.

## 5. Back up the fstab file

Create a backup to avoid data loss:
```sh
sudo cp /etc/fstab /etc/fstab.bak
```

## 6. Edit fstab

Open `/etc/fstab` in a text editor and append the disk configuration:
```sh
sudo nvim /etc/fstab

# ----- put your parameters ----- #
# /dev/sda1
UUID=54786EC5786EA608 /run/media/exd/hd1 ntfs3 rw,nosuid,nodev,relatime,uid=1000,gid=1000,iocharset=utf8,uhelper=udisks2 0 0
```

> [!note] 
> Use the information gathered in [[content/linux/Mounting Disks with fstab#^mount-params|step 2]].

### 7. Apply changes

Reboot or run the following to mount all fstab entries:
```sh
sudo mount -a
```

## Result

Your disk will now mount automatically at boot:
![[Pasted image 20251008145017.png]]  
_`uwsm` showing the mounted disk after boot._