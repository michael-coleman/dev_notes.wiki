[back to home](Home) | [Back to rsync](rsync)

Resuming partially completed transfers
=========================================

* The GO TO answer on this subject  
http://unix.stackexchange.com/questions/48298/can-rsync-resume-after-being-interrupted

**Takeaway** - `--append-verify` should probably be used if you want to resume
a transfer.  
But as per the answer, `--append | --append-verify` only works if `--partial`
was used to prevent the deletion of the paritally completed file. For more info
see my comment  
(but I verified this by testing anyway)


> It seems newer versions of rsync: *version 3.1.1  protocol version 31*  default to  deleting the temporary (e.g. `.TheFileYouAreSending.lRWzDC`) partially transferred files. IIRC the older versions behaved as per this answer, by default a failed transfer used to leave a `.TheFileYouAreSending.lRWzDC` type file. Nowadays it seems rsync cleans up after itself. Which makes sense, if those temporary files can't be used for a resume operation, then they are just clutter really. See `man rsync | less '+/By default, rsync will delete'`  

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

-----------------------------------------------------------------------
Resuming partially completed transfers
--------------------------------------
To enable rsync to resume a transfer you MUST SET THIS UP BEFORE THE
FAILURE, i.e. you

* MUST enable an option to use the "normal" filename on the destination
  this is because if you run rsync in its "resume" mode with --append 
  or --append-verify, it will ignore any files with the
  "partially completed" format, i.e. `.i_didnt_complete.lRWzDC`

so RIGHT AT THE OUTSET you need anticipate and setup resume with

* --partial
* --append
* --append-verify
  
then to resume a failed transfer, simply add 

* --append 
* --append-verify 

### how does --append-verify work
From `man rsync` 
--append presumes that the data that already exists on the receiving 
side is identical with the start of the file on the sending side.
therefore you run the risk that the source file has changed.

--append-verify supposedly performs a checksum hash on each block of each 
file and if they differ it will send the missing blocks, so like 
--append it only send the differing pieces but because also verifies
the two files are identical.  
Obviously there is extra computational and network data exchange as 
each block needs to be hashed and the results sent back to the source.
From testing its seems to work ok. 
