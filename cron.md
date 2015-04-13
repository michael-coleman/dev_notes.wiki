[Back to home](Home.md)

# Using Cron 

Note: remember not to have any extensions after script name you want to run in cron
more detail can be found by running
```
 man run-parts
``` 
 Also if you want to check what files/scripts are accepted and scheduled to run:
```
 sudo run-parts --test /etc/cron.daily
```

************

## intro to cron
for long version intro to cron see - <http://en.wikipedia.org/wiki/Cron>

******

## Crontab vs cron `daily`, `weekly`, `monthly`
Unless you need granular control over when your backups will be made, you might as well go with an entry to the weekly, daily or hourly cron which are set up by default in Ubuntu.  e.g.
```
/etc/cron.d
```

***********

## Edit cron using  `daily`, `weekly`, `monthly`
 I havent set up a script using `daily`, `weekly`, `monthly` versions yet
 but there a tutorial here - <http://theme.fm/2011/06/a-shell-script-for-a-complete-wordpress-backup-4/>

********

## edit using crontab

NOTE: 
I think when editing cron its best to use `crontab -e command then use vim to edit cronjob file, the other is to directly edit cronjob file - ** THINK THIS IS A BAD IDEA** I think I had trouble with this though as the file kept jumping around or something as the OS was creating it on the fly or something? 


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



