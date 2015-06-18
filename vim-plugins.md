[Back to home](Home.md) | [Back to vim](vim.md)

## Vim plugins

******

## NERDTree

* [NERDTree](vim-nerdtree.md)

******
## vim airline

* How to use themes with vim airline - <http://choorucode.com/2015/03/18/how-to-use-themes-in-airline/>

********
## nginx config file highlighting plugin
<http://zduck.com/2012/syntax-highlighting-for-nginx-in-vim/>
Note: need to change the following from the tutorial (to allow the plugin to pickup on all files and subdirectories)
File: `~/.vim/filetype.vim`
```
au BufRead,BufNewFile /etc/nginx/* set ft=nginx
```
