[Back to home](Home) | [Navigate direct to bash-scripting](bash-scripting)
 
# Shell tools

Note: keep alphabetical order when adding new items

------

## Alias (think this is a bash builtin)

alias -p will print all the assigned aliases - this will show the format, for if you want to create aliases 
```
alias -p
```

-----------------------------------------------------------------------------------
awk
----

* [awk](awk) - my notes on using awk

------------------------------------------------------------------------------------
curl (command line curl)
-------------------------

* [command line curl](command-line-curl)

------

## diff

* [diff](diff)

------

## File manipulation - **rm**, **mv**, **cp**

* [shell-file-management](shell-file-management)


------

## Find

* [find](find)

------

## gzipped files

unzip file "on the fly" so it can be passed into a program that cant deal with compression
(command shows the 3 column of text from <file>)
Note: doesnt seem to work if `gzip` used instead of `gunzip`
```
sudo gunzip -c access.log.14.gz | awk '{print $3}'

```

------

## ls

### list out directory grouping by directory, files
```
ls -l --color=always | grep ^d && ls -l --color=always | grep ^-
``` 

or put into function in `~/.bashrc`
```
function gls() {
    if [ $1 == "-a" ] 
    then
        ls -al --color=always | grep ^d && ls -al --color=always | grep ^-
    else
        ls -l --color=always | grep ^d && ls -l --color=always | grep ^-
    fi
}
```

------
## netstat

`netstat -plunt` - this captures a good collection of data and formats it in a good way

------

## nmap

* [nmap](nmap)

--------------------------------------------------------------------------------
ps
--

show a terminal shell's process tree including children?

    ps f -g<PID>

* see my [unix.stackechange question](http://unix.stackexchange.com/questions/264522/how-can-i-show-a-terminal-shells-process-tree-including-children)

------------------------------------------------------------------------------
rsync
------

* [rsync](rsync) 

------------------------------------------------------------------------------
tar
---

* [tar usage](tar)

------------------------------------------------------------------------------
tr
----

use `tr` to filter or constrain output to specified character classes.  
E.g. this tells `tr` only allow alphanumeric characters through

* ` tr -dc '[:alnum:]' < <some_STDIN>`

example to produce random password

    < /dev/urandom tr -dc '[:alnum:]\n' | head -c 10; echo

-----------------------------------------------------------------------------
wget
----

wget how to direct output to `/dev/null` ? - in case I dont want to save downloaded files ?

-------------------------------------------------------------------------------
xdg-open
---------

change default application

first detect mime-type
    file --mime-type <file>

then make an entry in gnome? gconf? database 
open file

    ~/.local/share/applications/mimeapps.list

e.g to make vlc the default player for `video/mp4` mimetype


    [Default Applications]
    ...
    video/mp4=vlc.desktop



----------
## youtube-dl

download audio (havent tested this)
```
youtube-dl --extract-audio --audio-format mp3 <url to playlist>
```

* source - <http://askubuntu.com/questions/564567/how-to-download-playlist-from-youtube-dl>
