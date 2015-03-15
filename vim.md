[Back to home](Home.md)

# Vim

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
 
* `:tabn` - (tabnext)  
* `tabp` -  - (tab previous)

***********

## Window splits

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

*********
## Syntax highlighting

to check how vim is detecting the current filetype
```
:set ft?
```
to set a filetype (and therefore enable syntax highlighting for it)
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
## vim plugin's

* nginx config file highlighting - <http://zduck.com/2012/syntax-highlighting-for-nginx-in-vim/>
Note: need to change the following from the tutorial (to allow the plugin to pickup on all files and subdirectories)
File: `~/.vim/filetype.vim`
```
au BufRead,BufNewFile /etc/nginx/* set ft=nginx
```

*********
## Managing how characters are displayed

help
```
:help listchars
```
* show vertical lines for tabs - <http://vim.wikia.com/wiki/See_the_tabs_in_your_file>
```
:set listchars=tab:\|\<Space>
```

to turn off fancy characters
```
:set nolist
```

*********
## Managing indentation

* <http://vimcasts.org/episodes/indentation-commands/>
