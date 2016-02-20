[Back to home](Home.md)

# Tmux

******

* Introduction - <https://www.youtube.com/watch?v=BHhA_ZKjyxo>
* Introduction - <https://www.youtube.com/watch?v=ZNM1KfqpyGo>
* Screen vs tmux - <https://www.youtube.com/watch?v=QxTse5Elq8s>

******

## Colour management

* [colour management](tmux-colour-management.md)  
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

* **kill (unresponsive) pane** - `C-b, x`  
source - <http://blog.infertux.com/2012/12/20/properly-close-a-frozen-ssh-session/>  
.  

******

## Example ~/.tmux.conf files

* <https://bitbucket.org/jasonwryan/centurion/src/2c63835765d143fe36cfa0c077882dfecc3267d7/.tmux/conf?at=default>

******

## Tmux Remote Server Sessions

Create a new session
```
$ tmux new-session -s <session_name>
```

* Detach from a session - `C-b`, `d`

list sessions - from inside a non-tmuxed terminal
```
$ tmux list-sessions
```
attach:
```
$ tmux attach -t <session name>
```

----------

tmux dump contents from copy mode save-buffer to system clipboard

    tmux save-buffer - | xclip -i -sel clipboard





