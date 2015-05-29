[Back to home](Home.md)

# Vim

*********
## Vim learning and reference materials

#### Vim tutor
to launch type `vimtutor` into BASH

#### Vim help files

* Basic navigating vim help - <http://unix.stackexchange.com/questions/197203/vim-what-is-the-correct-way-to-access-a-specific-help-file>
* search in **all** help files `:helpgrep <pattern>`
    * to move to next match `:cn`
    * to move to previous match `:cp`

*************
## Multiline editing - `-- VISUAL BLOCK --` mode
 
`ctrl + v` then `shift + i` to enter "special" -- INSERT -- mode

* For more detail see:  <http://vimcasts.org/episodes/selecting-columns-with-visual-block-mode/>

#### Append to the end of many lines
Note, starting middle of line may make easier to visualise
`ctrl + v`, `$` (shift + 4),  `shift + a` (append), then <text you want to append>, `esc`

* see - <https://www.youtube.com/watch?v=Ugop-lMFl9o>
*************

## Using Tabs (screen tabs - not indentation)

new tab
```
:tabnew
```
launch vim (from a command prompt - not inside vim itself) open **all** files in a directory with many tabs
```
$ vim -p *
```
launch vim (from a command prompt) **mulitple specified** files in a directory with many tabs
```
$ vim -p <file1> <file2> <file3> <file4> ....
```
To navigate between tabs:
either use 

* `[ctrl] + <pg up>` 
* `[ctrl] + <pg down>`  
or
 
* `gt` (or `:tabn`) to go to next tab
* `gT` (or `:tabp` or `:tabN`) to go to previous tab
* `#gt` (or `:tabn #`) to go to #th tab
* `:tabr` to go to first tab
* `:tabl` to go to last tab
* `:tabm` to move the current tab to the last position
* `:tabm #` to move the current tab to the #th position - **Note: order is 0 indexed**

***********

## Spliting Windows (and resizing splits)

split window
```
[ctrl+w] then 
s - split, or
v - vertical
```
move between windows
```
ctrl + w
```
 then simply use arrow keys

#### Resizing windows

* explanation for **horizontal resizing**- <http://vim.wikia.com/wiki/Resize_splits_more_quickly>

Resize window vertically (from command mode)
`<number of columns>` , `ctrl + w`, `>` or `<`  
e.g. to make current window edge move 10 cols to the right  
`10`,`ctrl + w`, `>`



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

************
## vimrc 

this block can be placed in a `/home/<user>/.vimrc`
```
" Mikes vim config
 
set number
set laststatus=2
```

*********
# vim plugin's

## How to generally install vim plugins
i.e. how the plugins vim interaction and install process works

Note: the "nginx config file highlighting"  plugin guide below could be used as a general how to guide, however I couldn't work out exactly how the plugins vim interaction and install process works, so this is a section that still needs to be filled out

## Specific plugin how to install guide
* nginx config file highlighting - <http://zduck.com/2012/syntax-highlighting-for-nginx-in-vim/>
Note: need to change the following from the tutorial (to allow the plugin to pickup on all files and subdirectories)
File: `~/.vim/filetype.vim`
```
au BufRead,BufNewFile /etc/nginx/* set ft=nginx
```

*********
## Showing invisibles

help
```
:help listchars
```
Note: to enable use of these custom characters, first need run `:set list`

* show vertical lines for tabs - <http://vim.wikia.com/wiki/See_the_tabs_in_your_file>
```
:set listchars=tab:\|\<a spacebar goes here>,eol:$
```

to turn off fancy characters
```
:set nolist
```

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


Move cursor to last line of file in vim  
`<ESC>G` - which translates to `ESC` then `Shift+g` on  keyboard layout

#### Move cursor back to first line

`gg`

#### Move to end of Line 
`$` or `shift +4` is end of line - but simply using the "end" key on keyboard is easier

#### Moving cursor to top, middle bottom of screen 

* `H`, move cursor to top of screen (i.e. high)
* `M`, middle of screen
* `L`, bottom (i.e. low)


 
**********
## Cuting, Copying and pasting

Select all 
`g` `g` `"` `+` `y` `G` - on keyboard is `g` , `g`, `shift + '`, `shift + =`, `y`, `shift + g`

***********
## Autocompletion (on local variables)

`ctrl +x` then `ctrl + p`

*********
## Search and Replace

As per this tutorial - <https://youtu.be/FqphRxOPuF8?t=1m53s> (forwarded to relevant section)  
note: vim search and replace uses **regular expressions**

* `s` substitute
* `%` means "applies to the whole file" (I think)
* `g` global - check all instances - as per normal regular expression
* `c` check/confirm that you do want to perform replace
```
:%s/<string-to-find>/<string-to-replace-with>/gc
```

*********
## Cutting, pasting tip tricks etc

duplicate a line - <http://stackoverflow.com/questions/73319/duplicate-a-whole-line-in-vim>  
go to line to be duped:`yyp`

***********
## NERDTree !

#### Installing

<https://www.youtube.com/watch?v=-GdaZ-Fuk9w>

* install pathogen (think its like a plugin manager/installer) - <https://github.com/tpope/vim-pathogen>
* get NERDTree - <https://github.com/scrooloose/nerdtree>

#### Configuring

preventing "opening new files in a split" behaviour - as per <https://groups.google.com/forum/#!topic/vim_use/_N1zmjuidHw>


>If you have `nohidden` set, and it sounds like you do, Vim won't let 
>you open a new file in an existing buffer if the buffer has changes. 
>To avoid the annoying warning prompt in this case, both Command-T and 
>evidently NERDTree just open in a split instead. 

>Try setting `:set hidden` (see `:h 'hidden'` for more details) if you 
>don't like this behavior. Then Vim will allow you to move buffers with 
>unsaved changes out of sight without any annoying prompts. It's quite 
>safe to use this setting as if you try to quit Vim without those 
>changes being saved it will still warn you. 


*************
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
