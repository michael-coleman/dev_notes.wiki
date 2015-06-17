[Back to home](Home.md) | [Navigate direct to shell-tools](shell-tools.md)

# Bash 

**********
## Documentations / Learning resources

* Bash man pages (official / Organised by chpater/category) - <http://www.gnu.org/software/bash/manual/>  
Gnu bash man pages / docs should be considered canonical - and TLDP guide referred to only if bash man pages dont explain fully proper.
* TLDP - bash learning guide - (Comprehensive - seems to be organised - but how?!) - <http://tldp.org/LDP/abs/html/index.html>
* Jame Panalucci advanced bash scripting - youtube video

**********
## reading in (sourcing?) the environment at shell launch

* good diagram here - <https://shreevatsa.wordpress.com/2008/03/30/zshbash-startup-files-loading-order-bashrc-zshrc-etc/>
***********
## command line shortcuts keys

#### Editing

* Delete from cursor position to **start** of line - `ctrl + w`
* Delete from cursor position to **end** of line - `ctrl + k`
* Delete word to the left - `alt + backspace`
* Delete word to the right - `alt + d` 
* Paste last deletion - `ctrl + y`

### Miscellaneous

* incremental backwards history search - `ctrl +r` (if first match isn't what you were wanting press `ctrl + r` again to cycle through the matches)
* undo - `ctrl + /`


***********
## Bash builtins

#### pushd, popd and dirs

* for docs on `pushd` and `popd` use `man bash` and run search e.g. `/popd`
* for docs on `dirs` - <https://www.gnu.org/software/bash/manual/html_node/Directory-Stack-Builtins.html>

#### Usage

when you run `pushd <directory-to-move-to>` it will push **current** directory to the top of the stack (its like saying *bash, remember where I am , because I might want to come back to it later* ) then bash will change to specified working directory.  
The `pushd` 'ed dir will then be accessable from the `dirs` stack.

add current directory to stack - *without changing directory*
```
pushd .
```
show directory stack - with dirs listed on separate line and numbered
```
dirs -v
```
Note: seems there is a tilde expansion problem when `popd` a directory with a `~` in it (i.e. any home directory).  
I was able to work out from 

* My unix.stackexchange question - <http://unix.stackexchange.com/questions/195812/how-can-i-popd-to-a-specific-directory>
* and also this article <http://www.thegeekstuff.com/2010/06/bash-tilde-expansion/> 

to change working dir to a  numbered directory from dirs stack  when directory contains a tilde, you can use:  
**Note:** when you do this, you will LOSE the last directory you `pushd` onto the stack!
```
cd ~+<number>
```
to remove a specific directory from the stack - without changing the working directory.  
WORKS even if the directory contains a tilde
```
popd -n +<number>
```


************
## For loops

* Good example introduction to for loops - <http://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO-7.html>
* Good video tut of examples - <https://www.youtube.com/watch?v=_8E4xpgAKv8>

********
## Testing / Debugging

show more detail in bash errors
```
bash -xu ./<script-name>
```

******
## shell options

to list shell options (at a command prompt)

* `set +o` for list of options applied by `set` command
* `shopt` for options set by `shopt`

 'sets' (or turns on) the bash $SHELLOPT option 'errexit'¬
 the bash interpreter has options, like any other program.¬
 these options are accessed with special switches to the set command¬
 (its possible 'set' will also set regular variables)¬
 for more info see 'man bash', search 'shell-builtin', then use 'pgdn'¬
 an explanation of 'set' is there¬
 you can view current $SHELLOPT settings will 'set -o'¬
 NOTE: bash has an unusual syntax for setting options¬
 set -o means the option is ON¬
 set +o means the option is OFF¬
 e.g. another way to set errexit option is: set -o errexit¬
 to turn off: set +o errexit¬



#### Resources

* 
* <http://unix.stackexchange.com/questions/210158/how-can-i-list-bashs-options-for-the-current-shell>




