[Back to home](Home)


Linux - general - system admin
================================


---------

* [Package management](ubuntu-packages) - managing packages (including how to show if a package is installed)

-----------

* [Managing startup of services on reboot](service-startup)
* [disk/block device management](linux-disk-management)

----------

## Using xset

info on settings
```
~$ xset q
```
To set mouse acceleration and threshold:
```
$ xset m <acc_mult/acc_div>  <threshhold> 
```
To use default
```
$ xset m default
```
By default the pointer (the on-screen representation of the pointing device) will go "acceleration" times as fast when the device travels more than "threshold" "mickeys" (i.e. would-be pixels) in 10 ms, including a small transition range. This way, the pointing device can be used for precise alignment when it is moved slowly, yet it can be set to travel across the screen in a flick of the wrist when desired. One or both parameters for the m option can be omitted, but if only one is given, it will be interpreted as the acceleration. If no parameters or the flag 'default' is used, the system defaults will be set.

If the "threshold" parameter is provided and is 0, the "acceleration" parameter will be used in the exponent of a more natural and continuous formula, giving precise control for slow motion but big reach for fast motion, and a progressive transition for motions in between. Recommended "acceleration" value in this case is 3/2 to 3, but not limited to that range.


------------

## Scaling Server Architecture

* Conceptual introduction into scaling concepts (in the context of nginx) - <https://www.digitalocean.com/community/tutorials/understanding-nginx-http-proxying-load-balancing-buffering-and-caching>  
Includes
    * HTTP proxying
    * Load balancing
    * Buffering
    * Caching  
.
*   understanding fast cgi proxying in nginx (not 100% sure if this is useful/relevant to topic of scaling - can be removed if not) - <https://www.digitalocean.com/community/tutorials/understanding-and-implementing-fastcgi-proxying-in-nginx>  
.
* List of DO tutorials tagged "scaling" - <https://www.digitalocean.com/community/tags/scaling?type=tutorials>

------

## Setting up swapfile

First, we can create an empty 1GB file by typing:

    sudo fallocate -l 1G /swapfile

We can format it as swap space by typing:

    sudo mkswap /swapfile

Finally, we can enable this space so that the kernel begins to use it by typing:

    sudo swapon /swapfile

The system will only use this space until the next reboot

* Source - <https://www.digitalocean.com/community/tutorials/how-to-install-laravel-with-an-nginx-web-server-on-ubuntu-14-04>

-----------------------------------------------------------------------------------
Server Status
-------------

### Message of the day

re-run message of the day

    sudo run-parts /etc/update-motd.d/

-----------------------------------------------------------------------------------
creating live USB's
-------------------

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