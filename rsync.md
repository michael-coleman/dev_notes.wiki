[Back to home](Home.md) | [Back to shell tools](shell-tools.md)

# rsync

*********

* rsync official website - <http://rsync.samba.org/>

**************

## Introduction to rsync / General Description

From the man page i.e.
```
$ man rsynch
```
Rsync  is a fast and extraordinarily versatile file copying tool.  It can copy locally, to/from another host over any remote shell, or to/from a remote rsync daemon. (including over SSH) It offers a large number of options that control every aspect of its behavior and permit very flexible  specification  of the set of files to be copied.  It is famous for its delta-transfer algorithm, which reduces the amount of data sent over the network by sending only the differences between the source files and the existing files in the destination.  Rsync is  widely used for backups and mirroring and as an improved copy command for everyday use.
Rsync  finds  files that need to be transferred using a "quick check" algorithm (by default) that looks for files that have changed in size or in last-modified time.  Any changes in the other preserved attributes (as requested by options) are made  on  the  destination file directly when the quick check indicates that the file’s data does not need to be updated.

*********

## Usage overview - with explanation of `-a` (--archive) option and also how/why/when the directory name you are copying from gets included in the new path or not 

From the man page:  

You use rsync in the same way you use rcp. You must specify a source and a destination, one of which may be remote.

Perhaps the best way to explain the syntax is with some examples:

    rsync -t *.c foo:src/

This  would transfer all files matching the pattern *.c from the current directory to the directory src on the machine
foo. If any of the files already exist on the remote system then the rsync remote-update protocol is  used  to  update
the file by sending only the differences. See the tech report for details.

       rsync -avz foo:src/bar /data/tmp

This  would recursively transfer all files from the directory src/bar on the machine foo into the /data/tmp/bar direc‐
tory on the local machine. The files are transferred in "archive" mode, which ensures that  symbolic  links,  devices,
attributes,  permissions,  ownerships,  etc. are preserved in the transfer.  Additionally, compression will be used to
reduce the size of data portions of the transfer.

       rsync -avz foo:src/bar/ /data/tmp

A trailing slash on the source changes this behavior to avoid creating an additional directory level at  the  destina‐
tion.   You can think of a trailing / on a source as meaning "copy the contents of this directory" as opposed to "copy
the directory by name", but in both cases the attributes of the containing directory are transferred to the containing
directory  on  the  destination.   In  other  words,  each of the following commands copies the files in the same way,
including their setting of the attributes of /dest/foo:

       rsync -av /src/foo /dest
       rsync -av /src/foo/ /dest/foo

Note also that host and module references don’t require a trailing slash to copy the contents of  the  default  direc‐
tory.  For example, both of these copy the remote directory’s contents into "/dest":

      rsync -av host: /dest
      rsync -av host::module /dest

You can also use rsync in local-only mode, where both the source and destination don’t have a ’:’ in the name. In this
case it behaves like an improved copy command.

See man page for more details

***********

## Usage examples

#### Using rsync to synch files from a remote server (from tutorial - I havent tried this yet)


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
* tutorial: <http://theme.fm/2011/06/a-shell-script-for-a-complete-wordpress-backup-4/>





