[Back to home](Home.md)

# Using Cron 


************

## Reference docs

* ubuntu cron - how to - <https://help.ubuntu.com/community/CronHowto>
* Cron wikipedia - <http://en.wikipedia.org/wiki/Cron>

***********

## Edit cron using  `daily`, `weekly`, `monthly`

#### location
All pre-timed cron files located in corresponding folders within `/etc` e.g.
```
/etc/cron.hourly/<script>
/etc/cron.daily/<script>
etc
```
**Note: remember not to have any extensions after script name you want to run in cron**  
more detail can be found by running
```
 man run-parts
``` 
 Also if you want to check what files/scripts are accepted and scheduled to run: (checks all scripts in the `/etc/cron.daily` folder`)
```
 sudo run-parts --test /etc/cron.daily
```

********

## edit using crontab

NOTE: 
I think when editing cron I have found its best to use `crontab -e` command then use vim to edit cronjob file, the other is to directly edit cronjob file - ** THINK THIS IS A BAD IDEA** I think I had trouble with this though as the file kept jumping around or something as the OS was creating it on the fly or something? 
i.e. 

Per `crontab` man page:

> Each  user  can  have their    own    crontab,    and    though  
> these    are    files   in `/var/spool/cron/crontabs`,  they are not  
> intended to be edited directly.

Files under `/var/spool` are considered temporary/working


USING nano 

open terminal type
```
$ crontab -e 
```
I think this will open a crontab specific to your user, alternatively (I guess if you need to run a cron as root user) use:
```
sudo crontab -e # although I havent tried this
```
Martin K used (during Auckland Linux talk)
```
sudo crontab -l -u root
```

Obviously change script name and path as needed 

MAKING SURE TO POINT IT TO THE PROPER /home/"username"/bin folder script file 
```
# mikes changes here 
# m h  dom mon dow   command 
30 12 * * * /home/michael/Desktop/database_mysql_backup_script.sh 
```
(this will run a backup at 30mins past 12pm every day, every week , every month, forever)

*********

# Testing

Then either run a  few test runs of cron, or simply periodically check the file folder where the backups should be appearing to make sure the backups are occuring as they should be. 

#### ENV variable issues

As Martin K said during his talk a shell launched by cron user will have a different (quite sparse) environment than the user you wrote the script as, to test create a script as follows, and run in a minutes time  
note: in this example script was run via a command added using `crontab -e` - which I believe is My user's "personal" cron.

```
#! /bin/bash

env
```
you will get output like this
```
LC_PAPER=en_NZ.UTF-8
LC_ADDRESS=en_NZ.UTF-8
LC_MONETARY=en_NZ.UTF-8
SHELL=/bin/sh
LC_NUMERIC=en_NZ.UTF-8
LC_TELEPHONE=en_NZ.UTF-8
PATH=/usr/bin:/bin
LC_IDENTIFICATION=en_NZ.UTF-8
PWD=/home/michael
LANG=en_NZ.UTF-8
LC_MEASUREMENT=en_NZ.UTF-8
SHLVL=1
HOME=/home/michael
LANGUAGE=en_NZ:en_AU:en_GB:en
LOGNAME=michael
LC_TIME=en_NZ.UTF-8
LC_NAME=en_NZ.UTF-8
_=/usr/bin/env

```




