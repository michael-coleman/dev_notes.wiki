[back to home](Home) | [back to linux-system-admin](linux-system-admin)

Disk / block device management
==============================

Partitions
-----------

### list partition size

    sudo lsblk

### Delete partition

    sudo fdisk /dev/<device>

From `fdisk`'s command prompt

* `p` - list partitions
* `d` - delete
* select partition/s
* `w` - write changes

------------------------------------------------------------------------------------
Disk labels
-----------

### list label

    sudo lsblk -o name,mountpoint,label,size,uuid


------------------------------------------------------------------------------------
Resources
---------

* Linux filesystem encryption tutorial - <https://www.youtube.com/watch?v=823k8Qk47T0>