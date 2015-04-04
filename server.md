[Back to home](Home.md)

# Server Administration

***********

* [Checklist for new server "base" builds](server-checklist.md) - Considerations and to do list of items when building a new server
* [LAMP install](lamp-install.md) - the apache, mysql php installs

*************
## Logrotate

you can update settings in

* Main/global logrotate settings - `/etc/logrotate.conf`
* Program specific settings,  `/etc/logrotate.d/`
    * e.g. apache logrotate config - `/etc/logrotate.d/apache`

possible settings

```
monthly
size 1000k
```
logrotate will give priority to file size, and, in this case - if file size is reached before month is up - log rotate will fire.  
To me this makes more sense as basically the log file sizes will be consistent even if the traffic is not -e.g. if the site is taken offline logrotate wont keep generating empty log files each week as is the default config.