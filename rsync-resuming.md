[back to home](Home) | [Back to rsync](rsync)

Resuming partially completed transfers
=========================================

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

