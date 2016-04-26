[back to home](Home) | [back to linux-system-admin](linux-system-admin)

Live USB's
==========

### It seems directly burning an iso seems most reliable - rather than using an (ubuntu) start up disk creator.

#### Delete existing partitions on USB (if they exist)

* See - [linux disk management](linux-disk-management)

### Format partition with a filesystem
It seems this method may not require deleting partitions prior, as I suspect it simply creates a new
**single** partition the size of the whole disk with a fat32 filesystem - which simply replaces old  
partition.  
This is clearly a functioning filesystem as I have mounted and copied a file to the USB/filesystem  
after running this command

    sudo mkfs.vfat -n 'live_USB' -I /dev/<device>


This command (note: newer versions of `dd` have the option `status=progress` - reports transfer progress every so often - but to transfer 1.4G only took couple mins anyway)

    sudo dd bs=4M if=/media/temp-user/ubuntu-16.04-desktop-amd64.iso of=/dev/sdb  && sync


seems to produce each partition defined in the iso and a label for each partition

    $ sudo lsblk -o name,mountpoint,label,size,uuid
    NAME     MOUNTPOINT   LABEL                    SIZE UUID
    sdb                   Ubuntu 16.04 LTS amd64   7.5G 2016-04-20-22-29-52-00
    ├─sdb1                Ubuntu 16.04 LTS amd64   1.4G 2016-04-20-22-29-52-00
    └─sdb2                Ubuntu 16.04 LTS amd64   2.3M B1F5-0A13

and partition is bootable

    $ sudo fdisk -l /dev/sdb
    Disk /dev/sdb: 7.5 GiB, 8011120640 bytes, 15646720 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: dos
    Disk identifier: 0x0e0e8e70

    Device     Boot   Start     End Sectors  Size Id Type
    /dev/sdb1  *          0 2902111 2902112  1.4G  0 Empty
    /dev/sdb2       2888004 2892739    4736  2.3M ef EFI (FAT-12/16/32)



### Resource

* This guy puts a partition on the USB before running `dd` - I suspect it possibly allows use of the rest of the USB? <https://youtu.be/oPpWvLa4LqU>
* This person has broken the process down quite a bit - <http://superuser.com/questions/591234/how-to-create-a-bootable-usb-from-a-bootable-iso-with-the-command-line-on-linux>