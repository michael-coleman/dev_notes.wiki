[Back to home](Home.md)

# Virtualbox

******

## Installation

```
sudo apt-get install virtualbox
```

#### Setup of Guest OS

> Notes for dealing with small screen size  
> If you have trouble managing windows inside the guest OS, because the installer window does  
> not fit the low resolution screen size, you can move the window with `Alt+F7`.  
> .  
> You can reduce terminal text size with `left_ctrl + -`

Once virtualbox installed on host machine, need 

* **ubuntu iso for guest OS**
* load iso and install on VM
* **Perform major post-install update of guest OS**  
This will be a big update approx. 300MBs **and could take hours due to the VM running pathetically slow until virtualbox guest additions installed** 

### install guest additions  

#### Heres what Ive tried **AND DOESNT WORK**

Note: none of these methods work even if the OS is updated

#### Install guest additions via repository

```
sudo apt-get install virtualbox-guest-dkms virtualbox-guest-utils virtualbox-guest-x11`
```

#### Get a usable screen resolution inside Ubuntu 14.04 Guest OS

here is what I have tried already

starting with a brand new install of Ubuntu 14.04 "inside" the VM

#### Install virtualbox guest additions - by loading `.iso` image on a virtual drive

* `sudo apt-get install virtualbox-guest-additions-iso` - **INSTALL THIS ON THE HOST MACHINE!**  
according to this [askubuntu - how to install virtualbox guest additions](http://askubuntu.com/questions/22743/how-do-i-install-guest-additions-in-a-virtualbox-vm)
this seemed to attempt to modify/build kernel modules, and there were some failures.  
.  
For more info on this process see the official virtualbox docs [installing guest additions on linux](https://www.virtualbox.org/manual/ch04.html#idp95340944)

**none of this worked** 
 
~~According to the official docs linked to above `dkms` needs to be installed, so I ran  
sudo apt-get install dkms
* Mount the iso - on the HOST virtualbox VM window (that the guest is running inside)
    * instructions from [official docs mounting iso](https://www.virtualbox.org/manual/ch04.html#mountingadditionsiso)
    * start VM and goto the window the guest VM is running in
    * from the file menu, select `'devices` -> `cd/dvd devices` -> `choose a virtual dvd/cd disk file`
    * location `/usr/share/virtualbox/VBoxGuestAdditions.iso`~~
 

In the past I have set this and it **didnt work**  
~~* Then set x86 virtualization settings (again inside the guest OS)
    1. Go to System settings → Software and Updates → Additional drivers
    2. Use x86 virtualization solutions...
    3. then reboot VirtualBox~~

Then what am I supposed to do - from there?

I have tried going into (from the host) virtualbox application -> file -> preferences -> display, then apply a "hint" of say 800x600.  
But when I start the virtual box the res. is still something like 640 x 480 
If I go into the guest OS'es display settings - there is still no option

here is a blog - which claims to have a fix - <http://sharadchhetri.com/2014/10/07/ubuntu-14-04-install-virtualbox-guest-additions-also-create-videos/>



