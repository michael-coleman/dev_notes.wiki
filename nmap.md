[Back to home](Home.md) | [back to shell tools](shell-tools.md)

# nmap

********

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