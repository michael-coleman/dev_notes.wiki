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

* **cut** from cursor position to **beginning of WORD** - `ctrl + w` or `alt + backspace`  
These sometimes behave differently under different circumstances, but seem to be basically the same
* **cut** from cursor to **end of WORD** - `alt + d` 
* **cut** from cursor position to **end** of line - `ctrl + k`
* **cut** from cursor position to **start** of line: `ctrl + u`
* Clear entire line - simply `ctrl + c` (best option I have found so far)  
* turn line into comment and cancel command (i.e. put a `#` in front of statement then break to a new prompt)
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

************

## COMPOUND COMMANDS 

* [COMPOUND COMMANDS](bash-compound-commands.md)  
Includes
    * Looping constructs
        * `for`
        * `while`
        * etc  
.
    * Conditional Constructs
        * `case`
        * `if` - see `man bash` has a reasonable documentation/example for using if
        * etc  
.
    * Grouping Commands

***********

## REDIRECTION

* [bash-redirection](bash-redirection.md)  
Includes
    * Redirecting `STDOUT` and `STDERR`
    * Redirecting to `/dev/null`
    * `HERE documents`

******

## SHELL BUILTIN COMMANDS

* [ bash-shell-builtin-commands]( bash-shell-builtin-commands.md)

includes

* `pushd`, `popd` and `dirs`
* `set` - also managing shell options using `set`


********
## Testing / Debugging

show more detail in bash errors
```
bash -xu ./<script-name>
```

******



