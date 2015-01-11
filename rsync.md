[Back to home](Home.md) | [Back to shell tools](shell-tools.md)

# rsync

### Introduction - what is rsync - how and where would you use it?
as the name r**sync** implies, its a synchroniser, i.e. its able to analyse and compare the remote folder/files against the local - then copy over **only** the difference - including *deleting* files on the remote folder if they were deleted on the local.  
In the case of a one off file transfer its extra complexity would likely make rsync a poor choice, and for development projects GIT already has this incremental changes only ability - when transferring over a network.  
Where rsync may be useful is in the context of **scheduled, automated backups from a remote server**.   
as per this tutorial:

* <http://theme.fm/2011/06/a-shell-script-for-a-complete-wordpress-backup-4/>

e.g. in the past my backups (databases from a server) have been full backups and they end up taking up tons of space.

**************

## Introduction to rsync

From the man page i.e.
```
$ man rsynch
```
Rsync  is a fast and extraordinarily versatile file copying tool.  It can copy locally, to/from another host over any remote shell, or to/from a remote rsync daemon. (including over SSH) It offers a large number of options that control every aspect of its behavior and permit very flexible  specification  of the set of files to be copied.  It is famous for its delta-transfer algorithm, which reduces the amount of data sent over the network by sending only the differences between the source files and the existing files in the destination.  Rsync is  widely used for backups and mirroring and as an improved copy command for everyday use.
Rsync  finds  files that need to be transferred using a "quick check" algorithm (by default) that looks for files that have changed in size or in last-modified time.  Any changes in the other preserved attributes (as requested by options) are made  on  the  destination file directly when the quick check indicates that the file’s data does not need to be updated.

Rsync is complicated about what switches etc need to be used, and its default behaviour will do unexpected things -like it seems that it might miss out info if you are not careful so more info needs to be gained about what commands need to be run with it



*********
## Using rsync to synch files from a remote server (from tutorial - I havent tried this yet)


To try rsync out create a new directory where you’d like to store your backup files and pump in the following:


```
#!

$ mkdir my_backups && cd my_backups
$ rsync example.org:/home/username/backups/* .
```

* If this command is to be run - prob need to specify the port # for SSH



Of course replace the example.org domain with your own, and the full path according to your setup. Rsync will receive an incremental file list from the server and will download the files that don’t exist in the directory where you’re pushing these files, in our case it’s the “dot”, meaning current directory, i.e. my_backups.

Try running this from time to time as more backups are created. For testing purposes you may set the backup cron to launch hourly or fine-tune it to once every few minutes just to see how the backup files are then downloaded to your local machine via rsync.

You may also configure rsync so that it doesn’t ask you for your SSH credentials when launching but to use a password file or an RSA key for SSH in general. There’s a great post on Oracle on how to do it, and this way you can use rsync in your task scheduler on your local machine, so that backups are downloaded automatically. I personally like to use an ssh-rsa key for password-less access to all servers I manage via an RSA key pair, but it’s up to you on which method to use.

* Also here is digital ocean **how-to-copy-files-with-rsync-over-ssh tutorial**- <https://www.digitalocean.com/community/tutorials/how-to-copy-files-with-rsync-over-ssh>
*************
## Resources
* here is a beginner tutorial on it - <https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories-on-a-vps>
* another beginner video - tut - <https://www.youtube.com/watch?v=pQsv-47iEzc>





