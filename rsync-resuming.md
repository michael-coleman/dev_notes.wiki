[back to home](Home) | [Back to rsync](rsync)

Resuming partially completed transfers
=========================================

-------------------------------------------------------------------------------
partial and target file naming - concepts
---------------------------------------------------

Default behaviour is that partially copied files are saved in their
target folders with names like:
`.TheFileYouAreSending.lRWzDC`.  
When a transfer fails and `--partial` is not set, this hidden file will
remain in the target folder under this cryptic name.  
This is probably what you want as it is immediately obvious it represents
a "broken" file.

--------------------------------------------------------------------------------------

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

