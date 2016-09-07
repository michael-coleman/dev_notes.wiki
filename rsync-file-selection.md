[Back to home](Home) | [Back to rsync](rsync)

File Selection
===============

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