[Back to home](Home.md)

# Tmux

******

* Introduction - <https://www.youtube.com/watch?v=BHhA_ZKjyxo>
* Introduction - <https://www.youtube.com/watch?v=ZNM1KfqpyGo>
* Screen vs tmux - <https://www.youtube.com/watch?v=QxTse5Elq8s>

******

## Colour management

* [colour management](tmux-colour-management.md)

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

## changing the color of tmux's statusbar

## Using tmuxline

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
The `tmuxline.vim` plugin should now have applied the currently selected color scheme of vim airline
* You can now exit vim (or continue using vim) and the `tmuxline` colors will persist

#### Getting this behaviour to get applied automatically to `.tmux.conf`

according to this blogger - <http://www.rousette.org.uk/blog/archives/tmuxline-and-promptline/>  
heres how she set up tmuxline

> tmuxline.vim sets the tmux status line to the same colour scheme that you are using with airline  
> within Vim. you can also configure the tmux status line more easily with ‘segments’ which get  
> automatically styled. The odd thing is that you do this within Vim. You can either use the  
> included themes and presets (layouts), or you can use simple configuration within your .vimrc to  
> set the theme and/or the layout to your preference. You then run a command (again within Vim)  
> that generates a file with the code tmux needs to configure itself. All you need to do then is  
> source the generated file in your .tmux.conf to have everything set up the way you want it even  
> before you have launched Vim. It feels a little odd doing it this way, but in practice, it works  
> well and keeps the configuration neat and easy to modify. 

## Directly editing/applying color config commands to `.tmux.conf` 

This is simpler, probably more reliable and better for learning how to configure tmux  
Note: havent tried or tested any of this

* solorized theme for tmux statusline - <https://github.com/seebi/tmux-colors-solarized>

******

## Showing git branch on tmux statusline
Havent worked out how to do this, but would be nice to have - or possibly to have within vim?  
.  
This looks promising

* <https://github.com/drmad/tmux-git>

Instructions are basically:

> Clone this project in your home directory, renaming the folder with a preceding dot for hiding it:

```
git clone git://github.com/drmad/tmux-git.git ~/.tmux-git
```
> Then, execute this line in a shell to add the script in the Bash initialization file  
> (usually .bashrc, replace if needed):

```
echo "if [[ \$TMUX ]]; then source ~/.tmux-git/tmux-git.sh; fi" >> ~/.bashrc
```

> Run tmux, cd to a Git repo, and enjoy :)

else google search

* <https://www.google.com/search?q=git+tmux+statusbar&oq=git+tmux+statusbar&aqs=chrome..69i57j69i64.6210j0j7&sourceid=chrome&es_sm=93&ie=UTF-8#q=git+branch+tmux+statusbar>

