[Back to home](Home.md)

# Using Docs for shell programs: man, less, info

------

## Use less instead of info pager for viewing info documentation

to replace `info` paging system for reading `info` pages, can replace with less e.g.
```
info sed | less
```

* source - <http://unix.stackexchange.com/a/1362/106525>

------

## Get less/man pager to show line number/position as a percentage

A few ways to do this

1. `man -P 'less -s -M +Gg' <program e.g. less, sed, bash etc>`
    * source - <http://stackoverflow.com/questions/1049350/unable-to-make-less-to-indicate-location-in-percentage>  
.
2. Go to the end of the man page with `Shift + g` then return to the beginning with `g`.  
you can return to your previous position with `'`,`'`.  
Less then has enough information to display the percentage of how far through the file you are. (You might need to type `-M` to get the long prompt.)
    * source - <http://stackoverflow.com/questions/1049350/unable-to-make-less-to-indicate-location-in-percentage/18427567#18427567> 
 
