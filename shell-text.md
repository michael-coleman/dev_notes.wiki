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

* [source-highlight](source-highlight.md)