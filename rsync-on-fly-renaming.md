[Back to home](Home) | [Back to rsync](rsync)

Renaming parent directory as you copy it
============================================

I.e. you have directory: `<project-original_name>` with subdirectories and you want to simply rename the parent level folder as you copy it.

You might think you  could do it with this command:

```
rsync -a <project-original_name> <project-new_name>
```
  
BUT, it seems because `<project-original_name>` has no `/` on the end, rsync interprets this as  
*"I want to keep the `<project-original_name>` as is, as a "directory object"*.  
So the `<project-original_name>` will be copied, as a "directory object" and put into the newly created `<project-new_name>`  target directory as an "extra" sub-directory inside the newly created target `<project-original_name>` directory.  **Which is typically not desired**

There are 2 options

1. Simply perform the action in 2 steps - and rename the folder after the transfer
2. This is not intuitively obvious but works 

```
% rsync -av adb/ askubuntu/adb_new_name
sending incremental file list
created directory askubuntu/adb_new_name
./
screen.png

sent 115,948 bytes  received 83 bytes  232,062.00 bytes/sec
total size is 115,797  speedup is 1.00
```

where the directory `askubuntu` already exists, but the `adb_new_name` didn't,
as the line

    created directory askubuntu/adb_new_name

suggests, rsync created the directory at run time, and the `adb/` meant it 
put the contents of the `adb` directory into the new directory it created.
