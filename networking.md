[Back to home](Home.md)

# Netwokring


* [Router - Thompson TG585v7](thompson-tg585v7.md) - configuring router
* [Vodafone / Huawei hg659](vodafone-hg659.md) - router + vodafone details
* [Comparison - routers available in NZ](https://docs.google.com/spreadsheets/d/1G-GvFs_EQDjUhCJ9evMTYSauLLdHGuP_Tk08G3US5H4/edit#gid=0)

************
## Wifi

#### Detecting available Wifi networks

```
sudo iw dev wlan0 scan | grep SSID
```

***********
## How to detect the configured gateway

```
route -n
```