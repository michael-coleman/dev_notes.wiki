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

* useful netstat command - `netstat -plunt`

***********
## nmap

* useful nmap command - `sudo nmap -n -p-` (no reverse lookup - faster + uses default -sS (TCP SYN scan)  + scan all ports 1 thru 65535) - Note takes a long time - approx. 10-15minutes 