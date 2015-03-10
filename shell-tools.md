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

```
sudo nmap -n -p-
````
(no reverse lookup - faster + uses default -sS (TCP SYN scan)  + scan all ports 1 thru 65535) - Note takes a long time - approx. 10-15minutes 