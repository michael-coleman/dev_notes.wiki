[Back to home](Home) | [Back to vim](vim)

Working with the argslist
=========================

The commands the argslist takes are similar but not the same as shell commands, e.g. 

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
