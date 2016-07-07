[Back to home](Home)

zsh
===

From what I can tell the zsh main website is here: 

* <http://zsh.sourceforge.net/>

zsh learning resources
-----------------------

* <http://www.bash2zsh.com/>
* <http://zshwiki.org/home/>


-----------------------------------------------------------------------------------

Completion
----------

* [zsh-completion](zsh-completion)

### 10,000 ft overview of zsh completion

Configuration of zsh completion as achieved through the `zstyle` directive - this is part of the `zutil` module and therefore [zstyle is documented there](http://zsh.sourceforge.net/Doc/Release/Zsh-Modules.html#The-zsh_002fzutil-Module) or `man zshmodules`

The structure of the `zstyle` builtin is:

    zstyle [ -e | - | -- ] pattern style strings ...
                             ^      
                            / 
                    context (see: man zshcompsys)  


`zstyle` are essential key value pairs `style` `strings` - the "context pattern" simply determines WHEN the corresponding key value pairs are applicable.  
I.e. context is what command you call e.g. `grep`, `curl` and how far through the command and cursor position etc. 

### Selection of the context - i.e. which "context string" is selected in a given 
situation?
this is like CSS , specificity and order of declaration

Structure of a context string
-----------------------------

    :completion:function:completer:command:argument:tag

* `function` - typically this is blank
* `completer` - The  completer  currently  active,  the  name  of the function, e.g. zsh inbuilt function `complete` without the leading underscore and with other underscores converted to
              hyphens`
* `command` - Im pretty sure this is the command itself, e.g. `grep`, `curl` - The command or a special -context-, just at it appears following the #compdef tag or the compdef function.
* `argument` - simply the argument to the command, e.g. `sed [option] {script as a string arg}`
* `tag` - They serve as a classification system for the matches - I think these may simply be the headings that zsh gives when offering completions, e.g. `Completing files` or `Completing hosts` etc
as per this command in `~/.zshrc`.

```
    # report what kind of completion zsh doing
    zstyle ':completion:*' format 'Completing %d'
```

----------------------------------------------------------------------------------------

Writing zsh completion functions
--------------------------------

### basics

* you need to update zsh's `$fpath` array so it will pull in your script.  
* naming convention for script is `_completionscript`
* I think the top line `# compdef cheat`  is what causes the script to load when using the command



* good guide - <https://github.com/vapniks/zsh-completions/blob/master/zsh-completions-howto.org>


----------------------------------------------------------------------------------------
miscellaneous commands
----------------------

* list expansions - `<C-x>, g`
    * source - <http://zsh.sourceforge.net/FAQ/zshfaq04.html>