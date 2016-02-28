[Back to home](Home.md) | [Back to Linux sysadmin](linux-system-admin.md)



Managing startup of services on reboot
=======================================

## Startup overview

* kernel -> init 

init will run scripts defined specific to itself i.e. upstart or systemd, and also for traditional UNIX SysV init.  

For services whose startup behavior is defined with **sys V init scripts** init/PID 1 will look for symlinks in directories and then invoke the symlinks/scripts for the runlevel

* `/etc/rc0.d/*`
* `/etc/rc1.d/*`
* `/etc/rc2.d/*` - think this is default
* `/etc/rc3.d/*` 
* etc...

----------

Listing services configured to start
-------------------------------------


    service --status-all

The services that have a [+] - (service name) will start on boot.  The ones with [-] - (service name) will not start on boot.

------------

Stop a service from starting on system boot
----------------------

If you want to disable a  service with a sysV init config (e.g. Apache and poss. MySQL) you need to remove or disable the corresponding symlink in appropriate `/etc/rc*.d` directory
e.g. for apache you would have a symlink pointing to apache init script

* `/etc/rc2.d/apache -> /etc/init.d/apache2`

#### Remove the symlink

    sudo update-rc.d -f <service> remove
e.g.

    sudo update-rc.d -f apache2 remove

#### To disable symlink

This renames to symlink from something like: `/etc/rc2.d/s19mysql` to `K81mysql`

    sudo update-rc.d <service> disable 2 

-------------

Reset defaults
--------------

It seems this will reset defaults - but poss only for sysV init scripts

    update-rc.d SERVICENAME defaults


