[back to home](Home) | [back to linux-system-admin](linux-system-admin)

Live USB's
==========

### It seems directly burning an iso seems most reliable - rather than using an (ubuntu) start up disk creator.
it also seems you need the blockdevice (usb stick) to have partition and a filesytem setup before you can burn/write the iso to it.  
This command

    sudo dd bs=4M if=/media/temp-user/3ae9487f-1652-400e-8136-fe63519941ed/14.04_OS_data_recovery/ubuntu-16.04-desktop-amd64.iso of=/dev/sdb  && sync

seems to produce each partition defined in the iso and a label for each partition

    $ sudo lsblk -o name,mountpoint,label,size,uuid
    NAME     MOUNTPOINT   LABEL                    SIZE UUID
    sdb                   Ubuntu 16.04 LTS amd64   7.5G 2016-04-20-22-29-52-00
    ├─sdb1                Ubuntu 16.04 LTS amd64   1.4G 2016-04-20-22-29-52-00
    └─sdb2                Ubuntu 16.04 LTS amd64   2.3M B1F5-0A13


### Resource

* <https://youtu.be/oPpWvLa4LqU>