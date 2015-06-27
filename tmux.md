[Back to home](Home.md)

# Tmux

******

* Introduction - <https://www.youtube.com/watch?v=BHhA_ZKjyxo>
* Introduction - <https://www.youtube.com/watch?v=ZNM1KfqpyGo>
* Screen vs tmux - <https://www.youtube.com/watch?v=QxTse5Elq8s>

******

## Colour management

* [colour management](tmux-colour-management.md)  
Includes
    * colour reference list
    * changing the color of tmux's statusbar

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

## Showing git branch on tmux statusline

* [Showing git branch on tmux statusline](tmux-git-branch-statusline.md)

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

