[Back to home](Home.md)

# Server backups
i.e. scheduled script which backs up files and / or databases and then getting those backup files off server.  
.  
firstly, assuming of course MySQL database server is fully setup and database tables are imported and running properly etc.

## Process overview

* create a script which makes a backup file/s - either comprising a mysql back up file and/or regular files
    * Note the script should **not contain mysql database password in plaintext** - see this serverfault question on details around it - <http://serverfault.com/questions/110738/using-mysqldump-in-cron-job-without-root-password>
* Load script into cron scheduler
* copy files from server to safe location

****************
## create a script which makes a backup file/s

### Create mysql dump
This script will create mysql dump file - but it should probably have variables added to it so its able to be better adapted to different situations


```
#!bash

#! /bin/bash
mysqldump -u root -pd3velopment simple_invoices > /home/wetpaint/.SI_backup/Dropbox/SI_invoice_backups/simple_invoices-BU_`date +%y%m%d`.sql

# this is a general form of template -which works- change folders, password, names etc as needed 

```


***************
##  Load script into cron scheduler


*************
## copy files from server to safe location


***************
## Resources 

* This script pretty much goes through the exact scenario - <http://theme.fm/2011/06/a-shell-script-for-a-complete-wordpress-backup-4/> 