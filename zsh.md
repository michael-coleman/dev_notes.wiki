[Back to home](Home)

zsh
===

Completion
----------

### 10,000 ft overview of zsh completion

Configuration of zsh completion as achieved through the `zstyle` directive - this is part of the `zutil` module and therefore [zstyle is documented there](http://zsh.sourceforge.net/Doc/Release/Zsh-Modules.html#The-zsh_002fzutil-Module) or `man zshmodules`

The structure of the `zstyle` builtin is:

    zstyle [ -e | - | -- ] pattern style strings ...
                             ^      
                            / 
                    context (see: man zshcompsys)  


When at a command prompt and 
