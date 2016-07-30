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

### info on settings

```
~$ xset q
```

### Set keyboard cursor speed!

    xset r rate <delay> <speed> 

where The delay is the amount of time that a key must be depressed before it  
will start to repeat and speed is a "bigger is faster" number.  example  
thats a significant, but not too radical increase in speed.

    xset r rate 265 55

defaults are

     auto repeat delay:  500    repeat rate:  33

if the above doesn't work another answer here - <http://askubuntu.com/a/198488/388102>  
From the answer:

The value limit is hardcoded in the system settings application (gnome-control-center in file `./panels/keyboard/gnome-keyboard-panel.ui:877`).

You can easily override it:

    gsettings set org.gnome.settings-daemon.peripherals.keyboard repeat-interval 15
    gsettings set org.gnome.settings-daemon.peripherals.keyboard delay 150

*As long as you don't change your settings from the gui, this setting should be persistent.*


### To set mouse acceleration and threshold:
```
$ xset m <acc_mult/acc_div>  <threshhold> 
```
To use default
```
$ xset m default
```
By default the pointer (the on-screen representation of the pointing device) will go "acceleration" times as fast when the device travels more than "threshold" "mickeys" (i.e. would-be pixels) in 10 ms, including a small transition range. This way, the pointing device can be used for precise alignment when it is moved slowly, yet it can be set to travel across the screen in a flick of the wrist when desired. One or both parameters for the m option can be omitted, but if only one is given, it will be interpreted as the acceleration. If no parameters or the flag 'default' is used, the system defaults will be set.

If the "threshold" parameter is provided and is 0, the "acceleration" parameter will be used in the exponent of a more natural and continuous formula, giving precise control for slow motion but big reach for fast motion, and a progressive transition for motions in between. Recommended "acceleration" value in this case is 3/2 to 3, but not limited to that range.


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

* [creating live USB's](linux-live-usb)

-----------------------------------------------------------------------------------
Mail agent
----------

* Urban penguin postfix and exim - <https://www.youtube.com/watch?v=2lhCs50Mdic>