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

* here is a beginner tutorial on it - <https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories-on-a-vps>
* another beginner video - tut - <https://www.youtube.com/watch?v=pQsv-47iEzc>
