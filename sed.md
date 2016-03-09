[Back to home](Home.md) | [Back to shell text manipulators](shell-text.md)

# Sed

------

## sed learning 

* Conner mcdaniel youtube lessons - <https://www.youtube.com/watch?v=1k7_7e5ugrY&list=PLUQzXLQ6jvHL-Kw9I5H6dvFHal-ynWSTA>
* Greymoire.com <http://www.grymoire.com/Unix/Sed.html#uh-48>

------
## Basic foundational concepts of sed

this command will make `sed` behave like `cat`
```
sed '' <file>
```
This command will make `sed` behave like `grep`
```
sed -n '/foo/p' <file>
```
i.e. 

* `-n` *no* automatic printing of the pattern space
* `/foo/` search for foo
* `p` print the pattern space - Im guessing where there are matches?

------

## Example use cases

------

### negative substitution

e.g.  have a file like this
```
# Allow all loopback traffic (lo0)
-A INPUT -i lo -j ACCEPT

# Accept all established inbound connections
-A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# I suspect this rule is generally applied by default config - if not, use:
-A OUTPUT -j ACCEPT
```
and want to add `iptables` to start of  lines (substitute `-A` with `iptables -A`)  but **dont** want to perform if line starts with `#` can use

```
sed -i '/^#/! s/-A/iptables -A/g' 02_configure-iptables-rules.sh.bak 
```
idea from stackoverflow <http://stackoverflow.com/questions/4953738/how-to-globally-replace-strings-in-lines-not-starting-with-a-certain-pattern>  
.  
------

### insert string into a new line/s  **after** a pattern match  

* <http://stackoverflow.com/questions/11694980/using-sed-insert-a-line-below-or-above-the-pattern>

------
### print all text within a range
e.g.
```
sed -n '/foo/, +12p' <file>
```
this will setup a range 

* starting (I believe) the first instance? of the string 'foo' through to:
* `+12` 12 more lines
* `p` (print) everything in the range

------

## setup a range then perform a `grep` style text match within it

Note: by playing around I, this seems to work - but I dont understand why:
```
cat -n <file> | sed -n '/foo/I, +25{/alias/p}'
```
per my question here - <http://unix.stackexchange.com/questions/206897/why-are-these-curly-braces-necessary-in-sed>

------

## Print line numbers on a text match

use `cat -n`, i.e.
```
cat -n <file> | sed -n '/foo/I, +15p'
```
note: `I` means case **i**nsensitive

------

## Append to **end of file** 

use `$a`
```
sed -i '$ased is nice!' <filename>
```

------

## insert after a particular line

This seems to simply use a 1 line range, e.g. `<lineNumber>i`.  
e.g. to target line #3

```
sed -i '3itext_to_be_inserted' <file>
```
