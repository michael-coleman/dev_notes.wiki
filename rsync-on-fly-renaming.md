[Back to home](Home) | [Back to rsync](rsync)

Renaming parent directory as you copy it
============================================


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
