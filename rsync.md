[Back to home](Home.md) | [Back to shell tools](shell-tools.md)

# rsync

*********

* rsync official website - <http://rsync.samba.org/>

*********
## Conceptual overview / introduction

### source directory - with and without trailing slash

 - with explanation of `-a` (--archive) option and also how/why/when the directory name you are copying from gets included in the new path or not 

You use rsync in the same way you use rcp. You must specify a source and a destination, one of which may be remote.  
.  
A trailing slash on the source changes behavior to avoid creating an additional directory level at  the  destination.   You can think of a trailing / on a source as meaning "copy the contents of this directory" as opposed to "copy  the directory by name", but in both cases the attributes of the containing directory are transferred to the containing directory  on  the  destination.   In  other  words,  each of the following commands copies the files in the same way,
including their setting of the attributes of /dest/foo:

       rsync -av /src/foo /dest         # i guess this is like take folder "foo" and put "foo" and its contents into "src" directory
       rsync -av /src/foo/ /dest/foo  # I guess this is like "take contents of foo", create a NEW "foo" folder in "/dest" and then put contents into it

### Options

```
rsync -a personal-shell-scripts-git-repo personal-shell-scripts-rsynced
```
will work fine and a diff of the source and target/destination directories will return EXIT 0 (contents are identical).  
But, with no explanation of what is happening.  
If you verbose output:
```
rsync -avh source/ destination
```
where

* `-v` alia `--verbose` is effectively the same as verbose with `cp`, `rm` etc
*  `-h` = human readable (note if you just use `-ah` this does nothing as `-h` has no output to format)  
Converts this `154,244 bytes` to this `154.24K bytes`
```
sent 154.24K bytes  received 2.04K bytes  312.55K bytes/sec
total size is 144.80K  speedup is 0.93
```
e.g. without `-h` i.e. `rsync -av`
```
sent 154,244 bytes  received 2,035 bytes  312,558.00 bytes/sec
total size is 144,798  speedup is 0.93
```

#### --progress


**********
# Usage examples

**************

## you have a typical directory with subdirectories and you want to simply rename the parent level folder

this command:
```
rsync -a personal-shell-scripts-git-repo personal-shell-scripts-rsynced
```
will create a new destination/target directory `personal-shell-scripts-rsynced` (if it doesnt yet exist) BUT because `personal-shell-scripts-git-repo` has no `/` on the end, shell/rsync interpret this as you saying *I want to keep the `personal-shell-scripts-git-repo` as is, as a "directory object" *, so then the `personal-shell-scripts-git-repo` will be copied, as a "directory object" and put into the newly created `personal-shell-scripts-rsynced`  target directory as an "extra" sub-directory inside the newly created target `personal-shell-scripts-rsynced` directory.  **Which is typically not desired**
e.g. 
```
personal-shell-scripts-rsynced/
└── personal-shell-scripts-git-repo  # "extra" directory
    ├── examples
    │   ├── admin-scripts
    │   │   ├── add-db.sh
    │   │   ├── add-site.sh
    │   │   ├── add-sudoer.sh
    │   │   ├── add-user.sh
    │   │   └── rm-site.sh
    │   ├── auto-update-maxmind-geolite2.sh
    │   ├── install-fail2ban.sh
    │   └── server-build.sh
    ├── readme.md
    └── staging
        ├── backup-scripts
        │   ├── backup_db.sh
        │   ├── restore_db.sh
        │   └── test-rsync-back-up
        ├── complete_build_server_core_base.sh
        ├── configure_iptables.sh
        └── install_fail2ban.sh

``` 
**The correct way to do this is**  
use: 
```
rsync -a personal-shell-scripts-git-repo/ personal-shell-scripts-rsynced
```
Which is saying: *make a new unix file object ` personal-shell-scripts-rsynced` and put the CONTENTS of `personal-shell-scripts-git-repo` directory in it*
#### Test
```
colordiff -r personal-shell-scripts-git-repo/ personal-shell-scripts-rsynced/; echo $?
```
returns EXIT code `0` (contents and/or directory structures are identical)

***********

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
* tutorial: <http://theme.fm/2011/06/a-shell-script-for-a-complete-wordpress-backup-4/>




