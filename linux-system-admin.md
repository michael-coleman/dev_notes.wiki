[Back to home](Home)


Linux - general - system admin
================================

-------------------------------------------------------------------------
Job control
-----------

* [linux job control](linux-job-control)

-------------------------------------------------------------------------

* [Package management](ubuntu-packages) - managing packages (including how to show if a package is installed)

-------------------------------------------------------------------------

* [Managing startup of services on reboot](service-startup)
* [disk/block device management](linux-disk-management)

-------------------------------------------------------------------------
Using xset
----------

* using xset - [xset](xset)



--------------------------------------------------------------------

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
Installing Ubuntu desktop
----------------------------

* [creating live USB's](linux-live-usb)
* [installing Ubuntu](installing-ubuntu)

-----------------------------------------------------------------------------------
Mail agent
----------

* Urban penguin postfix and exim - <https://www.youtube.com/watch?v=2lhCs50Mdic>