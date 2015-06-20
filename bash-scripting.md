[Back to home](Home.md) | [Navigate direct to shell-tools](shell-tools.md)

# Bash 

**********
## Documentations / Learning resources

* Bash man pages (official / Organised by chpater/category) - <http://www.gnu.org/software/bash/manual/>  
.
* TLDP - bash learning guide - (Comprehensive - seems to be organised - but how?!) - <http://tldp.org/LDP/abs/html/index.html>  
.
* Recommended by hi-rep SO user - <http://mywiki.wooledge.org/BashGuide>  
.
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

## SHELL BUILTIN COMMANDS

* [ bash-shell-builtin-commands]( bash-shell-builtin-commands.md)

includes

* `pushd`, `popd` and `dirs`
* `set`


************

## COMPOUND COMMANDS 

* [COMPOUND COMMANDS](bash-compound-commands.md) 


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




