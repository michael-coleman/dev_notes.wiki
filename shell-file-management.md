[back to home](Home.md) | [Back to shell tools](shell-tools.md)

# shell File manipulation

------

## cp (or rsync)

Note: `cp` could probably just be replaced with `rsync -avh`

**Confirmed** I have tested the following command and found it works:
```
 rsync -avh ~/www/02_experiments /tmp/mikes/
```
and checked result with:
```
$ colordiff -r /tmp/mikes/02_experiments/ ~/www/02_experiments/
$ echo $?
0
```

------

## mv

`mv` command is pretty trivally easy when `mv`'ing a single file, but when moving a directory and its contents:  (and *importantly* understanding whether or not if you do `mv` a directory and its contents - that the resulting structure - will be essentially the same, just with a different name for the top level directory - because any changes made to files in the shell are permanent - **there is no trash bin in the shell!**)  
I dont know if this is technically correct, but it seems to be inline with what I find when I run `mv <directory-with-subdirectories>`, is that command is basically *moving/renaming the filepath reference to the directory object*, and has no effect on the stuff underneath it.  
It seems to parallel what is happening on the physical disk itself, which is that the "directory object" and all of its contents essentially dont move, all that moves is the *pointer* to that object, and hence the operation is successful and the directory **and its contents** are retained into the "new" directory and no complicated use of options like "recursive", "copy symlinks " etc are necessary.  
.  
Regarding *"what happens if I specify a new, target directory that exists, or doesnt exist etc"*?  
`mv` is smart and pretty much always make the right decision when it comes to making a new directory etc and there (in my experience) will have no nasty surprises there

### moving files and folders from a subdirectory to its parent directory

```
find . -mindepth 1 -maxdepth 1 -exec mv -t.. -- {} +
```
as per - <http://superuser.com/questions/62141/how-to-move-all-files-from-current-directory-to-upper-directory>

------
## rm - removing/deleting files and folders

### How to delete all files in a directory but leave the directory itself

This is actually quite difficult, issues that need to be solved are:

* delete **recursively** down into subdirectories
* suppress any complains about non-existent filenames and arguments i.e. `rm -f`
* delete **hidden** files
* delete files that have spaces in them

Realistically I think the easiest option is:
```
rm -rfv <directory_name> && mkdir <directory_name>
```
Another one would be to use `find`'s `-exec` option or pipe to `xargs` (below):
```
find dontDeleteMe/* -print0  | xargs -0  rm -rv
```
**NOTE:** I have tested the command `find dirname/*` this doesnt capture hidden files**
You can delete hidden files with
```
find dontDeleteMe -print0  | xargs -0  rm -rv
```
But this will throw alot or errors **and** it will also delete the directory itself.

Note: I believe the `-0` option allows for the occurrences of filename with spaces in them 

source

* <http://askubuntu.com/questions/72446/how-to-remove-all-files-and-subdirectories-in-a-directory-without-deleting-the-d>

Another option is:

```
rm -r images/*
```
But this wont delete hidden files, to delete hidden files, you have to specify:

    rm -r images/* images/.*

This will lead to an error like

    rm: cannot remove `.' directory `images/.'
    rm: cannot remove `..' directory `images/..'

source - <http://unix.stackexchange.com/questions/12593/how-to-remove-all-the-files-in-a-directory/12610#12610>

but it will delete hidden files. An approach without errormessage is, to use find/delete with mindepth. This is gnu-find. 

    find images -mindepth 1 -delete

yet another option again is
```
rm -rf .* *
```

------

## Confirming new folders/files are same as previous

Can use

* `diff -r`
* `tree -a` - to count files and directories
* may be able to use some derivative of `find . | wc -l` - if need to get fancy
See the sections on those commands for more details
* also Phpstorm can do this with `compare  directories` - note: if it doesnt work try reloading, as I have had to do that in the past 

------

## Recovering deleted files

* An stackexchange question using `foremost` utility - <http://unix.stackexchange.com/questions/207928/recover-deleted-files-using-foremost>
