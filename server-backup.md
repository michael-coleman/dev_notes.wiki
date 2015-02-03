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
This script will create mysql dump file - **this works** (obviously need to change paths, username etc)but it should probably have variables added to it so its able to be better adapted to different situations

```
#!bash

#! /bin/bash
mysqldump -u root -pd3velopment simple_invoices > /home/wetpaint/.SI_backup/Dropbox/SI_invoice_backups/simple_invoices-BU_`date +%y%m%d`.sql

# this is a general form of template -which works- change folders, password, names etc as needed 

```
proposed (but untried solution thats a bit tidier)

```
#!bash

#! /bin/bash

# IMPORTANT - this script generates a different sql dump file than phpmyadmin export
# need to be careful about what settings are used.

NOW=$(date +"%Y-%m-%d_%Hhrs_%Mmins")

# -----------------------------------------------------
# MySQL credentials
# -----------------------------------------------------
# IMPOTANT - these credentials shoulld not be here is plain text
# a solution should be mplemented like ths
# http://serverfault.com/questions/110738/using-mysqldump-in-cron-job-without-root-password 
#
DB_NAME=""
DB_USER=""
DB_PASS=""

# Filename to save sql dump as
# this can have $NOW appended to show the date in the final file name
DB_FILE="backup.sql"

mysqldump --add-drop-table -u$DB_USER -p$DB_PASS $DB_NAME > $DB_FILE

```


***************
##  Load script into cron scheduler

Because the `cron` part is pretty generic to cron , its detaild [on cron page](cron.md)

*************
## rsync - copy files from server to safe location

The key point here is that the file copy process **SHOULD BE CALLED FROM THE DESTINATION COMPUTER - ** NOT sent from the server - as this requires that the server stores/has access to the destination computer/dropbox folder etc, which means if the box is compromised, a hacker would have the same level of access as the server.  
.  
Like cron, rsync is a generic program - My [notes on using rsync are here](rsync.md), where there are notes about synching remote files from a server.  
Go to the heading - *Using rsync to synch files from a remote server*


***************
## Resources 

* This script pretty much goes through the exact scenario - <http://theme.fm/2011/06/a-shell-script-for-a-complete-wordpress-backup-4/> 