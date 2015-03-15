[Back to home](Home.md)

# Shell text manipulation

### Intro - what are the differences - grep, sed and awk
awk and sed are completly different than grep. awk and sed are text processors. Not only do they have the ability to find what you are looking for in text, they have the ability to remove, add and modify the text as well (and much more). 

awk is mostly used for data extraction and reporting. sed is a stream editor
Each one of them has its own functionality and specialties.

************

##  Grep

to grep into a directory recursively (and show the line numbers) :
~~~~
$ grep -nr textToSearch /folderpath
~~~~
Remove comments and blank lines in a config file
```
grep -v '^;' php.ini | grep -n -v '^$'
```
********
## Awk

unzip file "on the fly" so it can be passed into a program that cant deal with compression
(command shows the 3 column of text from <file>)
Note: doesnt seem to work if `gzip` used instead of `gunzip`
```
sudo gunzip -c access.log.14.gz | awk '{print $3}'

```


