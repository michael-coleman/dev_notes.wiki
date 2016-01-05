[Back to home](Home.md)

# Networking


* [Vodafone / Huawei hg659](vodafone-hg659.md) - router + vodafone details
* [Comparison - routers available in NZ](https://docs.google.com/spreadsheets/d/1G-GvFs_EQDjUhCJ9evMTYSauLLdHGuP_Tk08G3US5H4/edit#gid=0)

************
## Wifi

#### Detecting available Wifi networks

```
sudo iw dev wlan0 scan | grep SSID
```
------
## spoof mac

    sudo service network-manager stop
    sudo ifconfig wlan0 down
    sudo macchanger -m XX:XX:XX:XX:XX:XX wlan0
    sudo ifconfig wlan0 up
    sudo service network-manager start

MAC addresses

    18:f4:6a:ba:b6:4d

******

## vnstat - track session specific data usage on a network interface

```
vnstat --live 1 -i wlan0
```
I also asked a question about this on superuser? (or one of the staxckexchange sites)

***********
## How to detect the configured gateway

```
route -n
```
DESCRIPTION: route

> Route manipulates the kernel's IP routing tables.  Its primary use is to set up static routes  to  specific
> hosts or networks via an interface after it has been configured with the ifconfig(8) program.   
> When the add or del options are used, route modifies the routing tables.  Without these options, route dis‐  
> plays the current contents of the routing tables.
>  
> -n  show numerical addresses instead of trying to determine symbolic host names. This is useful  if  you
              are trying to determine why the route to your nameserver has vanished
