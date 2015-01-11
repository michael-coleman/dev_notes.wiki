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
## copy files from server to safe location

The key point here is that the file copy process **SHOULD BE CALLED FROM THE DESTINATION COMPUTER - ** NOT sent from the server - as this requires that the server has access to the destination computer/dropbox folder etc, which means if the box is compromised, a hacker would have the same level of access as the server.

* from this backup wordpress tutorial - <http://theme.fm/2011/06/a-shell-script-for-a-complete-wordpress-backup-4/>
(I havent confirmed this works yet)

If you’re running a Mac or a Linux environment locally then your system has all the UNIX tools to help you grab your files. If you’re running Windows, you should Google for “rsync windows” or some other tool that will let you grab your files over the SSH protocol.

WordPress Backup Rsync in Action

Why rsync is the right tool? Well there’s no right or wrong when it comes to utility programs, there are many others that help you achieve the same (or almost the same) results. I picked rsync because it’s simple enough to use from the command line and in a task scheduler, and can take off the load and bandwidth by only grabbing the new files without having to re-download the old backups every time it runs.

To try rsync out create a new directory where you’d like to store your backup files and pump in the following:


```
#!

$ mkdir my_backups && cd my_backups
$ rsync example.org:/home/username/backups/* .
```

Of course replace the example.org domain with your own, and the full path according to your setup. Rsync will receive an incremental file list from the server and will download the files that don’t exist in the directory where you’re pushing these files, in our case it’s the “dot”, meaning current directory, i.e. my_backups.

Try running this from time to time as more backups are created. For testing purposes you may set the backup cron to launch hourly or fine-tune it to once every few minutes just to see how the backup files are then downloaded to your local machine via rsync.

You may also configure rsync so that it doesn’t ask you for your SSH credentials when launching but to use a password file or an RSA key for SSH in general. There’s a great post on Oracle on how to do it, and this way you can use rsync in your task scheduler on your local machine, so that backups are downloaded automatically. I personally like to use an ssh-rsa key for password-less access to all servers I manage via an RSA key pair, but it’s up to you on which method to use.

***************
## Resources 

* This script pretty much goes through the exact scenario - <http://theme.fm/2011/06/a-shell-script-for-a-complete-wordpress-backup-4/> 