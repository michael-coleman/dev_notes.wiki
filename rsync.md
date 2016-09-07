[Back to home](Home) | [Back to shell tools](shell-tools)

rsync
=====

Resources / documentation
--------------------------

* rsync official website - <http://rsync.samba.org/>

----------------------------------------------------------------------------------------
File selection
--------------

* [File selection](rsync-file-selection)

--------------------------------------------------------------------------------
Resuming partially completed transfers
--------------------------------------

* [resuming partially completed transfers](rsync-resuming)

-----------------------------------------------------------------------------------------
Verbose output:
---------------

* [increasing output verbosity and human readability](rsync-verbosity)

---------------------------------------------------------------------------
Progress - showing progress for large or web transfers
------------------------------------------------------

* [showing progress for large or web transfers](rsync-show-progress)

----------------------------------------------------------------------------
Specific use case examples
-------------------------------

* [renaming parent directory as you copy it](rsync-on-fly-renaming)
* [how to exclude directories](rsync-exclude-files

--------------------------------------------------------------------------------------


### Copy/synch files from a **remote** server directory to a local directory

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
rsync -avh --info=progress2 -e 'ssh -p <port#>' <user>@<REMOTE-IPadress>:/<remote/filepath/including/dir/of/project/to/be/copied> /<localpath-to-backup-storage-dir>/
```
.  
.  
.  
### Copy/synch files from a **local directory** to  ** a remote server directory**

Basic command

```
rsync -avh  <local-directory> -e 'ssh -p <port#>' remote_user@remoteIPaddress:/<directory>
```
.  
.  
.
### using SSH private keys
 
It seems if you already have a private SSH key setup on your server, rsync will automatically use that when you use the `-e 'ssh -p 1234' remote_user@remoteIPaddress:/<directory>` command

* this way you can use rsync in your task scheduler on your local machine, so that backups are downloaded automatically. 

* Also here is digital ocean **how-to-copy-files-with-rsync-over-ssh tutorial**- <https://www.digitalocean.com/community/tutorials/how-to-copy-files-with-rsync-over-ssh>  
.  
-------------------------------------------------------------------------------

## Resources

* here is a beginner tutorial on it - <https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories-on-a-vps>
* another beginner video - tut - <https://www.youtube.com/watch?v=pQsv-47iEzc>
* tutorial: <http://theme.fm/2011/06/a-shell-script-for-a-complete-wordpress-backup-4/>




