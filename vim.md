[Back to home](Home)

Vim
===

Vim learning and reference materials
-------------------------------------

### Core Vim help files

Note, vim seems to break its documentation up into 2 main sections  
According to vim docs:

* USER MANUAL: These files explain how to accomplish an editing task.
* REFERENCE MANUAL: These files explain every detail of Vim.

### `helpgrep`
search in all help files `:helpgrep <pattern>`, note it seems you don't need quotes  
around the pattern. e.g. this works for a search on "w >>"

    :helpgrep w >>

This generates a quicklist
    * to move to next match `:cn`
    * to move to previous match `:cp`

-----------------------------------------------------------------------------------------
Vim Basics
----------

Note: Items in this section are organised in the same way as the vim docs



---------------------------------------------------------------------------------
Getting Started
---------------

### |usr_04.txt| Making small changes

* [|04.4|  Visual mode](vim-visual-mode)
    * Multiline editing - `-- VISUAL BLOCK --` mode (SELECTING BLOCKS in docs)


---------------------------------------------------------------------------------
Basic editing
---------------


### |insert.txt|    Insert and Replace mode


* 7 [Insert mode completion |ins-completion|](vim-autocompletion) - 
    * **Autocompletion**
    * **INSERT COMPLETION POPUP MENU** - popupmenu-completion

#### Notes
When you are in `INSERT` mode and you enter completion `^X` mode by pressing `ctrl + x` you will get a list of available completions, e.g.
```
-- ^X mode (^]^D^E^F^I^K^L^N^O^Ps^U^V^Y)
```
------

 Note: Items in this section are **NOT** organised in the same way as the vim docs


------

## Using Tabs (screen tabs - not indentation)

* [Using tabs](vim-managing-tabs)

------

## Spliting Windows (and resizing splits)

* [spliting windows](vim-split-windows)

------
## File detection for syntax highlighting

to check how vim is detecting the current filetype
```
:set ft?
```
to manually set a filetype (and therefore enable syntax highlighting for it)
e.g. to set as a `.conf`
```
:setf conf
```



------
## Managing indentation

* <http://vimcasts.org/episodes/indentation-commands/>  
Good overall tut., covers things like

* `>>` to indent a single line of code
* `how to indent many lines`
* etc

------
## moving around

* [Moving around](vim-moving-around)
 
------
## Cuting, Copying and pasting

* [cut-copy-paste](cut-copy-paste-vim)
    * registers

------

## Searching and substitution

* [vim-regex-search-replace](vim-regex-search-replace)

### To capture the word under the cursor for use in search

`/` (enter search mode), `ctrl + r`, `ctrl + w`  

* source - <https://youtu.be/MP-FxMl0frk?t=18s>

# .

------

=================================
# useful core vim combo's
=================================

Quote a word, using single quotes

   ciw '' Esc P

* `:'<,'>w! >>~/.tmux.conf` - append visual selection to a file
* `:'<,'>w! ~/.tmux.conf`   - replace a file with the visual selection
* `:'<,'>w !bash`           - run the selection as bash commands

### Argslist

```
:argdelete ## --> delete all files from the args list
:buffdo argadd % --> add all buffers to arglist
:args ## --> now we just make the arglist have the square bracket
```

------

===============================================
#     Plugins
===============================================

### nerdcommenter

Note: `<leader>` is `\`

* list of commands - <https://github.com/scrooloose/nerdcommenter>

### .
 
### NERDTree

* [NERDTree](vim-nerdtree)

### .

### vim airline

* How to use themes with vim airline - <http://choorucode.com/2015/03/18/how-to-use-themes-in-airline/>

### .

### nginx config file highlighting plugin

<http://zduck.com/2012/syntax-highlighting-for-nginx-in-vim/>
Note: need to change the following from the tutorial (to allow the plugin to pickup on all files and subdirectories)
File: `~/.vim/filetype.vim`
```
au BufRead,BufNewFile /etc/nginx/* set ft=nginx
```

### .

### vim-surround

* [vim-surround](vim-surround)

# .

### Dbext and sql-completion

* [dbext-sql-completion](dbext-sql-completion)

## .

------

===========================
# Scripting
===========================



## managing variables

show the value of a variable  as per - <http://stackoverflow.com/questions/2078271/get-current-value-of-a-setting-in-vim>  
just add a `?` - this will get the current value - and not change it
```
:set <variable>?
```
e.g. 
```
:set hidden?
``` 

-------------

Executing Shell commands in vim
--------------------------------

The documentation for this is in:

> user_21.txt | go away and come back  
> **Section:**  
> 21.2    Executing shell commands

Note: you can't open this directly, you need to open help then navigate to it


------
## Colorschemes

* explanation / outline of vims colorscheme system - <http://andrewradev.com/2011/08/06/making-vim-pretty-with-custom-colors/>