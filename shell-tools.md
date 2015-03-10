[Back to home](Home.md)

# Shell tools

************

##  Grep

to grep into a directory recursively (and show the line numbers) :
~~~~
$ grep -nr textToSearch /folderpath
~~~~

***************
## rsync

* [rsync](rsync.md) 

**********
## netstat

`netstat -plunt` - this captures a good collection of data and formats it in a good way

***********
## nmap

good summary of commands
```
nmap -h | less
```
use `-v`, `-vv` or `nmap --stats-every 10s`,  `-v` is very useful for giving status reports on long duration scans, e.g.
```
sudo nmap -v -p- <target ip>
```


(no reverse lookup - faster + uses default -sS (TCP SYN scan)  + scan all ports 1 thru 65535) - Note takes a long time - approx. 10-15minutes 
```
sudo nmap -v -n -p-
```
specify a range of ports, e.g. ports 1000-3000
```
nmap -p 1000-3000 <target IP>
```

*********

## gzipped files

unzip file "on the fly" so it can be passed into a program that cant deal with compression
(command shows the 3 column of text from <file>)
Note: doesnt seem to work if `gzip` used instead of `gunzip`
```
sudo gunzip -c access.log.14.gz | awk '{print $3}'

```

