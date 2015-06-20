[Back to home](Home.md) | [Navigate direct to shell-tools](shell-tools.md)

# Bash 

**********
## Documentations / Learning resources

* Bash man pages (official / Organised by chpater/category) - <http://www.gnu.org/software/bash/manual/>  
Gnu bash man pages / docs should be considered canonical - and TLDP guide referred to only if bash man pages dont explain fully proper.
* TLDP - bash learning guide - (Comprehensive - seems to be organised - but how?!) - <http://tldp.org/LDP/abs/html/index.html>
* Recommended by hi-rep SO user - <http://mywiki.wooledge.org/BashGuide>
* Jame Panalucci advanced bash scripting - youtube video

**********
## reading in (sourcing?) the environment at shell launch

* good diagram here - <https://shreevatsa.wordpress.com/2008/03/30/zshbash-startup-files-loading-order-bashrc-zshrc-etc/>
***********

## command line shortcut keys

Apparently these bindings are provided by the readline library, which is maintained by bash maintainer Chet Ramey, but I m not sure of the relationship between `bash` and `readline`

#### Editing

* **cut** from cursor position to **start** of line - `ctrl + w`
* **cut** from cursor position to **end** of line - `ctrl + k`
* **cut** from cursor to start of word - `alt + backspace`
* **cut** from cursor to end of word - `alt + d` 
* **Paste** - `ctrl + y`

### Miscellaneous

* **search previous commands** backwards history search - `ctrl +r` (if first match isn't what you were wanting press `ctrl + r` again to cycle through the matches)
* **undo** - `ctrl + /`

* GOOD resource for more command line shortcuts - <http://teohm.com/blog/2012/01/04/shortcuts-to-move-faster-in-bash-command-line/>  
Note: 

* It seems `alt` is the "meta" key for Gnome terminal on Ubuntu, and also
* need to escape/bypass the meta key using `super/windows` key, e.g.
    * Move forward a word is: `super + alt + f`
    * Move backwards a word is `alt + b`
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

## COMPOUND COMMANDS 
i.e. structures which can perform a command multiple times 

### Looping Constructs

#### For loops

* Good example introduction to for loops - <http://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO-7.html>
* Good video tut of examples - <https://www.youtube.com/watch?v=_8E4xpgAKv8>
.  
.  

### Conditional Constructs

#### Case statements
structure of a case statement

```
CASE in **word**
    pattern )
        list;;
    pattern )
        list;;
ESAC
```

********
## Testing / Debugging

show more detail in bash errors
```
bash -xu ./<script-name>
```

******
## shell options

the bash interpreter has options, similar to how PHP options are set in `.ini` files.  
these options are accessed with special switches to the `set` command  
NOTE: bash has an unusual syntax for setting options  

* set -o means the option is ON  
* set +o means the option is OFF  

for example one way to set errexit option is: 

* `set -o errexit`
* to turn off: `set +o errexit`  

You could then verify with:
```
michael@trusty-ssd:/usr/share/man$ set +o
+ set +o
set +o allexport
set -o braceexpand
set -o emacs
set +o errexit
set +o errtrace
...
```


### to list shell options (at a command prompt)

#### echo $SHELLOPT

#### 'set -o' or `set +o` 
for list of options applied by `set` command
e.g. 
```
michael@trusty-ssd:/usr/share/man$ set -o
+ set -o
allexport       off
braceexpand     on
emacs           on
errexit         off
errtrace        off

```
or
```
michael@trusty-ssd:/usr/share/man$ set +o
+ set +o
set +o allexport
set -o braceexpand
set -o emacs
set +o errexit
set +o errtrace
set +o functrace
set -o hashall

```

#### `shopt` 
 for options set by `shopt`


#### Resources

* Urban penguin "shell variables" - <https://youtu.be/3BZzFRPYU_I?t=6m6s>
* <http://unix.stackexchange.com/questions/210158/how-can-i-list-bashs-options-for-the-current-shell>




