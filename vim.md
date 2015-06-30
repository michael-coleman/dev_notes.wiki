[Back to home](Home.md)

# Vim

*********
## Vim learning and reference materials

#### Vim help files

* Basic navigating vim help - <http://unix.stackexchange.com/questions/197203/vim-what-is-the-correct-way-to-access-a-specific-help-file>
* search in **all** help files `:helpgrep <pattern>`
    * to move to next match `:cn`
    * to move to previous match `:cp`

*************

## Making small changes - section |usr_04.txt|

* [visual-mode](vim-visual-mode.md)

### |04.4|  Visual mode

#### Multiline editing - `-- VISUAL BLOCK --` mode (SELECTING BLOCKS in docs)
 
`ctrl + v` then `shift + i` to enter "special" -- INSERT -- mode

* For more detail see:  <http://vimcasts.org/episodes/selecting-columns-with-visual-block-mode/>

#### Append to the end of many lines
Note, starting middle of line may make easier to visualise
`ctrl + v`, `$` (shift + 4),  `shift + a` (append), then <text you want to append>, `esc`

* see - <https://www.youtube.com/watch?v=Ugop-lMFl9o>
*************

## Using Tabs (screen tabs - not indentation)

* [Using tabs](vim-managing-tabs.md)

***********

## Spliting Windows (and resizing splits)

* [spliting windows](vim-split-windows.md)

*********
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

*********

## Plugins

* [plugins](vim-plugins.md)

*********
## Managing indentation

* <http://vimcasts.org/episodes/indentation-commands/>  
Good overall tut., covers things like

* `>>` to indent a single line of code
* `how to indent many lines`
* etc

*********
## moving around

* [Moving around](vim-moving-around.md)
 
**********
## Cuting, Copying and pasting

* [cut-copy-paste](cut-copy-paste-vim.md)
    * registers


***********
## Autocompletion (on local variables)

`ctrl +x` then `ctrl + p`

*********
## Regex + Searching + Replace

[vim-regex-search-replace](vim-regex-search-replace.md)


***********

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

**********
## Colorschemes

* explanation / outline of vims colorscheme system - <http://andrewradev.com/2011/08/06/making-vim-pretty-with-custom-colors/>
