[back to home](Home) | [Back to rsync](rsync)

Resuming partially completed transfers
=========================================

* The GO TO answer on this subject  
http://unix.stackexchange.com/questions/48298/can-rsync-resume-after-being-interrupted

### Takeaway

the default rsync command will not allow resuming failed transfers.  
If you suspect the transfer may fail and you want to be able to resume a partially completed transfer  
you need to use the `--partial` option with the original command.  e.g.

(rsync pass you suspect might fail)

    rsync -av --progress --partial big_file.mkv  /tmp/mikes/test_rsync/

*Then if the operation fails*  

    rsync -av --progress --partial --append-verify big_file.mkv  /tmp/mikes/test_rsync/

Note: during a "resume" command `--append-verify` should probably be used if you want to resume
a transfer.  
But - again - as per the answer, `--append | --append-verify` only works if `--partial`
was used to prevent the deletion of the partially completed file. 

### Newer rsync's delete the temporary files by default
(I verified this by testing)

> It seems newer versions of rsync: *version 3.1.1  protocol version 31*  default to  deleting the temporary (e.g. `.TheFileYouAreSending.lRWzDC`) partially transferred files. IIRC the older versions behaved as per this answer, by default a failed transfer used to leave a `.TheFileYouAreSending.lRWzDC` type file. Nowadays it seems rsync cleans up after itself. Which makes sense, if those temporary files can't be used for a resume operation, then they are just clutter really. See `man rsync | less '+/By default, rsync will delete'`  


