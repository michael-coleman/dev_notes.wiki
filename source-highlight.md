[Back to home](Home.md) | [Back to shell text manipulators](shell-text.md)

# source-highlight

******

this program is capable of reading a code/text file applying syntax highlighting to it.  
It seems to have alot of options, e.g. it is used to give `less` syntax highlighting, see [personal less wiki page](less.md) for more info on this

******

### Install instructions

<http://blog.tersmitten.nl/how-to-enable-syntax-highlighting-in-less.html>

******

## Use `source-highlight` to printout syntax highlighted code to the terminal
this is basically like `cat <file>` but syntax highlighted
```
source-highlight -s bash -o STDOUT -i <input-file> --out-format=esc
```  
where

* `-i <file>` is input file
* `-s` specifies file type (for when `source-highlight` cant work it out itself) 
* `-o STDOUT` is necessay else it produces and html file

* Source - <http://unix.stackexchange.com/questions/122284/how-can-i-get-less-or-cat-to-use-color-in-the-output-from-cat-of-my-bashrc-si>

******

## Use source-highlight to produce syntax-highlighted HTML

I think this is basically the default behaviour, i.e. this should do it (havent tested though)

```
source-highlight -s <file-type> -i <input-file> --out-format=esc
```  
