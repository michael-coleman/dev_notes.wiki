[Back to home](Home) | [Back to shell tools](shell-tools)

rsync
=====

Table of contents (this is a long page)
---------------------------------------

* [https://github.com/michael-coleman/dev_notes/wiki/rsync#resources--documentation](resources / documentation)
* [File selection - determining if a file/s should be syncronised/copied]()

----------------------------------------------------------------------------------------
Resources / documentation
--------------------------

* rsync official website - <http://rsync.samba.org/>

----------------------------------------------------------------------------------------
File selection
--------------

determining if a file/s should be syncronised/copied.  
consider a simple rsync command like:

    rsync -av --progress source/ /tmp/mikes/rsync_transfers

### How does rsync decide WHAT files it will send / copy?
by default, rsync WILL SEND the file if:

 * the target is completely missing the file (this is pretty obvious)
 * the mtime on the source is NEWER than the target (atime generally 
   does nothing onl linux anyway)
 * the filesize changes on the source (bigger or smaller)
 
Note: if the ctime on the source is NEWER rsync WONT send the file, 
which kind of makes sense as permissions generally only matter to the
local site they affect.
  
So in summary rsync basically says to itself 

> "if the file has changed on the source in any way - except 
permissions - I'll SEND IT"

and again the source is always considered the single source of truth so
it overwrites the target.
So - it you made an update to a file on the TARGET - rsync says "aha 
there is a difference - Ill copy the source and overwrite the target".  
In the case the changes made on the target would be overwritten as the
source overwrites the target.  
For this reason, you need to make sure ONLY to make updates to the 
source!

--------------------------------------------------------------------------------
Resuming partially completed transfers
--------------------------------------

* [resuming partially completed transfers](rsync-resuming)

NOTE: rsync DOES NOT RESUME by default.  
I believe if you want rsync to be able to resume a partially completed transfer  
you need to do some setup / option before you run rsync.  
<br><br>
I suspect normally its just easier to start the process again from scratch.<br><br>
  it will transfer the entire file/s 
from "source_dir" - even if a partially completed transfer exists in 
the target.
* If a file with the same name exists in the target - it will be  
overwritten
IT DOES NOT SYNC BY DEFAULT 
   
Generally if there are partially completed files or other extraneous 
files in target, they will remain and rsync will just keep ADD'ing files.



-----------------------------------------------------------------------------------------


## Usage

### Verbose output:

```
rsync -avh source/ destination
```
where

* `-v`, `--verbose` is effectively the same as verbose with `cp`, `rm` etc
*  `-h` = human readable (note if you just use `-ah` this does nothing as `-h` has no output to format)  
e.g. `-h` would convert `154,244 bytes` to:`154.24K bytes`  
.  
Note: the command `-vvv` supposedly give very verbose output.  
For example if you rsync'ed a project folder and some files were not copied due to permissions reasons, rsync would return a `exit 23` code (partial transfer due to error), the `-vvv` option apparently would give an explanation of the code and save having to look up the "EXIT CODES" section in `man rsync`. However, I have found this command causes rsync to freeze/hang during the copy operation.  

.  
.  
.  

### Progress - showing progress for large or web transfers

**Important - in order to get this to work properly you need to have these 3 things sorted**  
More info on these items below


* `--info=progress2`
* `--no-inc-recursive`
* `-h` - also good to have

### `--info=progress2`
This option shows statistics based on the whole transfer, rather than individual files.  
Note: If for any reason rsync prints output to screen it will break the fixed position output of `--info=progress2`.  
e.g. avoid `-v` or try suppressing output with `--info=name0`  

#### Also need to force rsync to not "incrementally recursive scan"

* per this SO answer - <http://stackoverflow.com/a/22004775/4668401>

example
```
rsync -a --info=progress2 --no-inc-recursive QuoteNOW -e 'ssh -p <port#>' remote-user@104.131.128.63:/tmp/mikes
```

#### Commonly mentioned - but not so useful progress commands

* `--progress` 

ONLY gives a % completion status on **individual** files  
i.e. Without using any kind of  `--progress` option you will see a list of all the files as they are being transferred (if you use `-v` option) - but not a general overview progress % indicator 

------
## Specific use case examples

### you have directory: `<project-original_name>` with subdirectories and you want to simply rename the parent level folder as you copy it.

this command:
```
rsync -a <project-original_name> <project-new_name>
```
will create a new destination/target directory `<project-new_name>` (if it doesnt yet exist).  
BUT because `<project-original_name>` has no `/` on the end, rsync interprets this as  

> "I want to keep the `<project-original_name>` as is, as a "directory object"  

So the `<project-original_name>` will be copied, as a "directory object" and put into the newly created `<project-new_name>`  target directory as an "extra" sub-directory inside the newly created target `<project-original_name>` directory.  **Which is typically not desired**

There are 2 options

1. Simply perform the action in 2 steps - and rename the folder after the transfer
2. use: 
```
rsync -a <project-original_name> <project-new_name>
```
Which is saying: *make a new unix file object `<project-new_name>` and put the **CONTENTS** of `<project-original_name>` directory in it*  
.  
.  
.  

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
.  
.  
### How to exclude directories

If you had web project and you didnt want to include the `tmp` folders, e.g. with simple invoices, this command nicely leaves all the file and folders underneath the `/tmp` folder, but leaves the `tmp` folder itself.
```
rsync -a --exclude 'tmp/*' 06_simple_invoices_prod /tmp/mikes/
```
If you wanted to exclude the `tmp` directory itself as well as everything underneath it, this works:
(Note that the `/` is used on the end of `tmp` e.g. `--exclude 'tmp/'` according to the rsync man page this is significant as it tells rsync it is a directory, especially because this particular command is not "anchored" with a prefixed `/`. I think this may mean that anytime the string "tmp" appears **anywhere** in a path - that file/path is excluded)
```
rsync -a --exclude 'tmp/' 06_simple_invoices_prod /tmp/mikes/
```
Notes on relative paths of `--exclude` option - <http://askubuntu.com/questions/349613/how-to-exclude-a-folder-from-rsync> 

Sources

* Exclude example using a file containing a list of excludes - <http://askubuntu.com/questions/349613/how-to-exclude-a-folder-from-rsync>
* <http://www.thegeekstuff.com/2011/01/rsync-exclude-files-and-folders/>


------

## Resources

* here is a beginner tutorial on it - <https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories-on-a-vps>
* another beginner video - tut - <https://www.youtube.com/watch?v=pQsv-47iEzc>
* tutorial: <http://theme.fm/2011/06/a-shell-script-for-a-complete-wordpress-backup-4/>




