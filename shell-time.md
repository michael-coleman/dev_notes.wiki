[Back to home](Home.md)

# Working with time in the shell

-------

## get the current timestamps of a file

    stat <file>

## Change the timestamps of a file

Touch can set the access and modified times of a file directly. Altering the "change" (i.e. the attribute recording the last time meta data like permissions were changed) is alot more difficult.  

* `-d` - takes a "human readable string"
* `-t` - takes a "machine readable" value, e.g. 201512100101 - which is actually alot easier to read and use.  The reason you might need to use a human readable is when you don't know the existing value at the time of script creating, e.g. your script needs to read it (say from a log file) and then modify it e.g. "+5 minutes"



## Formatting

To print a MySQL style string from a file (which you could use command substitution to pass into touch) you can use `date`

* Note: date is GOOD for producing formated timestamps because it lists its formats in `man date`

example

    $ date -r test_touch "+%g%m%d%H%M"
    1512151200