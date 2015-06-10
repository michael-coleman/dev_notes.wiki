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

Note: Without using any kind of  `--progress` option you will see a list of all the files as they are being transferred (if you use `-v` option) - but not a general overview progress % indicator

* `--progress` ONLY give a % completion status on individual files

The `--info=progress2` option shows statistics based on the whole transfer, rather than individual files. 
Note: Use this flag without outputting a filename (e.g. avoid -v or specify --info=name0 if you want to see how the transfer is doing without scrolling the screen with a lot of names.
e.g.
```
rsync -a --info=progress2  QuoteNOW -e 'ssh -p <port#>' remote-user@104.131.128.63:/tmp/mikes
```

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

## Using rsync to copy/synch files **from a remote server directory** to a **local directory**

Basic functioning -i.e. I have tested it and it works - rsync command - fetch file from remote to local 
When using rsync - ssh public/private key is required to be setup to 
allow for script to run unattended

Options

*  -a, is well known archive option (needed 90% of the time especially as it provides copy directory recursively and preserves all files and their attributesq)
* -v, report verbosely
* --progress, show progress of trasnfer
* -h, --human-readable, Output numbers in a more human-readable format
* -`e`, I believe this means (to bash itself) "execute this snippet between single quotes" - but not totally sure, I treat it that way and its worked without problems so far, e.g. when need to specify a  directory on a remote machine (whether its source or target) just use `-e 'ssh -p <port #>' <user>@<remote IP address:/<directory>`
e.g. if fetching from a  remote machine
```
rsync -avh --progress -e 'ssh -p <port#>' <user>@<REMOTE-IPadress>:/<remote/filepath/including/dir/of/project/to/be/copied> /<localpath-to-backup-storage-dir>/
```

***********

## Using rsync to copy/synch files from a **local directory** to  ** a remote server directory**

Basic command

```
rsync -avh  <local-directory> -e 'ssh -p <port#>' remote_user@remoteIPaddress:/<directory>
```

*************

## using SSH private keys
 
It seems if you already have a private SSH key setup on your server, rsync will automatically use that when you use the `-e 'ssh -p 1234' remote_user@remoteIPaddress:/<directory>` command

* this way you can use rsync in your task scheduler on your local machine, so that backups are downloaded automatically. 

* Also here is digital ocean **how-to-copy-files-with-rsync-over-ssh tutorial**- <https://www.digitalocean.com/community/tutorials/how-to-copy-files-with-rsync-over-ssh>

******

## How to exclude directories

* Exclude example using a file containing a list of excludes - <http://askubuntu.com/questions/349613/how-to-exclude-a-folder-from-rsync>
* <http://www.thegeekstuff.com/2011/01/rsync-exclude-files-and-folders/>


*************

## Resources

* here is a beginner tutorial on it - <https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories-on-a-vps>
* another beginner video - tut - <https://www.youtube.com/watch?v=pQsv-47iEzc>
* tutorial: <http://theme.fm/2011/06/a-shell-script-for-a-complete-wordpress-backup-4/>




