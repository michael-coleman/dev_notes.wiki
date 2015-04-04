[Back to home](Home.md)

# Server Administration

***********

* [Checklist for new server "base" builds](server-checklist.md) - Considerations and to do list of items when building a new server
* [LAMP install](lamp-install.md) - the apache, mysql php installs

*************
## Logrotate

you can update settings in

* Main/global logrotate settings - `/etc/logrotate.conf`
* Program specific settings (which override global/system conf) in folder:  `/etc/logrotate.d/` e.g.
    * `/etc/logrotate.d/apache` - apache logrotate config 
    * `/etc/logrotate.d/rsyslog` - **This contains the /var/log/syslog (main system log file)** logrotate config 
        * (The fact it has the same name as rsyslog application seems to be coincidence as that is the config that comes with default Ubuntu install)
        * This config seems to contain log rotate for quite a few other application log files like
            * `/var/log/auth.log` (ssh service)
            * `/var/log/kern`
            * `/var/log/debug`
            * `/var/log/mail`

possible settings

```
monthly
size 1000k
```
logrotate will give priority to file size, and, in this case - if file size is reached before month is up - log rotate will fire.  
To me this makes more sense as basically the log file sizes will be consistent even if the traffic is not -e.g. if the site is taken offline logrotate wont keep generating empty log files each week as is the default config.