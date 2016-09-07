[Back to home](Home) | [Back to rsync](rsync)

Rsync - showing progress for large transfers
===========================================

Note: this is a way to report the overall progress for the entire operation, not on an
 individual file by file basis.  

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