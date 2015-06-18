[Back to home](Home.md)

# Tmux

******

* Introduction - <https://www.youtube.com/watch?v=BHhA_ZKjyxo>
* Introduction - <https://www.youtube.com/watch?v=ZNM1KfqpyGo>
* Screen vs tmux - <https://www.youtube.com/watch?v=QxTse5Elq8s>

******
## How to read the tmux man keybindings

e.g. this command:  
`C-o` - Rotate the panes in the current window forwards, is actually  
prefix key (`ctrl + b`), `ctrl + o`


******
## Pane management

This section is under WINDOWS AND PANES in man pages

* Reorient panes - `ctrl+b`, `space`
    * Source - <http://superuser.com/questions/493048/how-to-convert-2-horizontal-panes-to-vertical-panes-in-tmux>

* Resize panes - `ctrl + b`, `ctrl + <arrow keys>` 

******

## tmuxline - changing the color of tmux's statusbar

* Repo - <https://github.com/edkolev/tmuxline.vim>

## Installation + config

Basically this is a bit of a tricky thing to setup. 
Heres what I have tested and know works:

1. pull the git repo down and put `tmuxline.vim` folder into `~/.vim/bundle` folder

```
git clone https://github.com/edkolev/tmuxline.vim ~/.vim/bundle/tmuxline.vim
```
at this point the colors of the currently chosen **vim airline** theme will be applied to the tmux status line, but I believe only when you perform the following:
(from a brand new shell/terminal)

* launch tmux `$ tmux`  
At this point you still have the default tmux status line
* launch vim `$ vim`

******

## Showing git branch on tmux statusline
