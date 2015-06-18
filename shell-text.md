[Back to home](Home.md)

# Shell text manipulation

********
# Awk

unzip file "on the fly" so it can be passed into a program that cant deal with compression
(command shows the 3rd, 5th, 13th column of text from <file>)
Note: doesnt seem to work if `gzip` used instead of `gunzip`
```
sudo gunzip -c access.log.14.gz | awk '{print $3, $5, $13}'

```
#### Colorize columns + filter via regular expression (similar to grep)

e.g. colorize the `DPT=3128` output on iptables
```
sudo tail -f iptables.log | awk '/DROPPED/ {print $1,$2, $3, $7, $8, $11, $18, "\033]33m" $20 "\033]39m"}' 
```

************

#  grep, egrep

* [grep, egrep](grep.md)

********

# less, zless

* [less, zless](less.md)


************

# sed

* [sed](sed.md)

******

# source-highlight

*[source-highlight](source-highlight.md)

this program is capable of reading a code/text file applying syntax highlighting to it.  
It seems to have alot of options, e.g. it is used to give `less` syntax highlighting, see [personal less wiki page](less.md) for more info on this

### Install instructions

<http://blog.tersmitten.nl/how-to-enable-syntax-highlighting-in-less.html>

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
