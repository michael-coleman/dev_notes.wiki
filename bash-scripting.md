[Back to home](Home.md)

# Bash 

**********
## Documentations / Learning resources

* Bash man pages (official / Organised by chpater/category) - <http://www.gnu.org/software/bash/manual/>  
Gnu bash man pages / docs should be considered canonical - and TLDP guide referred to only if bash man pages dont explain fully proper.
* TLDP - bash learning guide - (Comprehensive - seems to be organised - but how?!) - <http://tldp.org/LDP/abs/html/index.html>
* Jame Panalucci advanced bash scripting - youtube video

***********
## Bash builtins

#### pushd, popd and dirs

* for docs on `pushd` and `popd` use `man bash` and run search e.g. `/popd`
* for docs on `dirs` - <https://www.gnu.org/software/bash/manual/html_node/Directory-Stack-Builtins.html>

#### Usage

add current directory to stack (e.g. if complicated path obtained via , say nautilus)
```
pushd .
```
show directory stack - with dirs listed on separate line and numbered
```
dirs -v
```

************
## For loops

* Good example introduction to for loops - <http://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO-7.html>
* Good video tut of examples - <https://www.youtube.com/watch?v=_8E4xpgAKv8>

********
## Testing / Debugging

show more detail in bash errors
```
bash -xu ./<script-name>
```