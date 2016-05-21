[Back to home](Home) | [Back to vim](vim)

Working with the argslist
=========================

Notes:  
By default the arglist is generated when vim is started by passing files as arguments  
to vim. To use the arglist this way means closing and restarting vim - and is not  
very practical.  

### working with the arglist at runtime

The arglist is a bit hard to work with once you have one established, therefore if  
you ran a command and it didn't set up the arglist the way you wanted, its usually
easiest to just re-establish the argslist from scratch with a new command.  
Although this might work (I haven't tested)

    :arg **/*.cpp	All *.cpp files in and below current directory.
    :argadd **/*.h	And all *.h files.


> The commands the argslist takes are similar but not the same as shell commands, e.g. 

This will not work

    :args $(cat somefile_containing_filenames)

this will work

    :args `find . -maxdepth 1 -type f`

Note: need to be careful about expansion of tokens passed to the subshell, e.g. 
if you wanted to pass `*` you would likely need to use something like `\\*`

#### fill argslist with all files from project
this is actually not bad as it seems to ignore hidden files (`.git`) by default  
and seems an ok way to include all files from a project.  

    :args **/*

other commands

```
:args **/*.sh
:argdelete ## --> delete all files from the args list
:buffdo argadd % --> add all buffers to arglist
:args ## --> now we just make the arglist have the square bracket
```

* resource -introduction/overview to argslist <http://vimcasts.org/episodes/meet-the-arglist/>
* <http://vimcasts.org/episodes/populating-the-arglist/>
