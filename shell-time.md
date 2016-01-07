[Back to home](Home.md)

# Working with time in the shell

-------

## get the current timestamps of a file

    stat <file>

## Change the timestamps of a file

Touch can set the access and modified times of a file directly. Altering the "change" (i.e. the attribute holding the last time meta data like permissions were changed) is more difficult.  

* `-d` - takes a "human readable string"
* `-t` - takes a "machine readable" value, e.g. 201512100101 - which is actually alot easier to read and use.  The reason you might need to use a human readable is when you don't know the existing value at the time of script creating, e.g. your script needs to read it (say from a log file) and then modify it e.g. "+5 minutes"


## Formatting

### date
To print a MySQL style string from a file (which you could use command substitution to pass into touch) you can use `date`

* Note: date is GOOD for timestamps in a specific format because it lists available output formats in `man date`.  

### --date="STRING" option
You can specify a date using this option
Note it doesn't explicitly tell you the format it accepts for `--date=.......` option, but the format of the output from the normal `date` command works.  
Formats like this also work

    date --date="19-FEB-12" +%s

example using the modified date of a file 

    $ date -r test_touch "+%g%m%d%H%M"
    1512151200


## touch -d formats - human readable strings and adjusters

These are the formats I have discovered that work

    +/-X seconds
    +/- days

### Exmple use cases

* `touch -d "$(date) - 2days" test_touch`
* `touch -d "$(date) -1000seconds" test_touch`
* `touch -d "$(date -r test_touch) -1000seconds" test_touch`

### using date to output (reformat) a time you tell it to

passing epoch as argument

    $ date --date='@1147483647'
    Sat May 13 13:27:27 NZST 2006

or 

    $ orig=1147483647
    $ new=$(( $orig - 3600*24*2 ))
    $ date --date="@$new"
    Thu May 11 13:27:27 NZST 2006



Getting / outputting epoch time
Note: `date`'s  `--time`, `-t` argument accepts ISO time, e.g.

    $ date --date="2006-01-01T12:00" +%s
    1136070000
