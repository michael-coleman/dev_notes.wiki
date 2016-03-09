[Back to home](Home.md)

# Managing packages in Ubuntu

--------

## General resources

* What is the real difference between “apt-get” and “aptitude”? - <http://unix.stackexchange.com/questions/767/what-is-the-real-difference-between-apt-get-and-aptitude-how-about-wajig?rq=1>

---------

What does apt-get update do?
----------------------------

I believe when `sudo apt-get update` is run first makes some determinations about what OS, what version/release, 32 or 64bit you are running etc, then looks at the repo's specified in  `/etc/apt/sources.list` and based on this info it makes requests to all the repo's for details about the software packages (and those packages metadata, version, architecture, dependencies etc) these repos hold which is appropriate to your system.  
I believe the repos respond by providing this data bundled in `packages.gz` files. 
apt then downloads and extracts the data contained inside and then insert into corresponding files in 

* `/var/lib/apt/lists`

These `/var/lib/apt/list` files are

* grouped according to the repository they represent
* **each lists file** represents a subsection of the repository specific to:
    * your OS (window, linux)
    * your release of your operating system - trusty, wily etc
    * I think CPU/OS architecture 32 or 64bit

The list files themselves contain:

* what software packages are contained in that particular subgroup of the respository
* those packages' versions
* info on how to locate the actual `.deb` installer for the package
* dependencies that package has


When the package version contained in the corresponding `/var/lib/apt/list` file shows a version newer than what you currently have - `apt` will generally upgrade the package to that version the next time you run `apt-get upgrade package`.  
Note: from my investigations, it seems the `/var/lib/apt/list` index/info files don't seem to contain info about older packages - the new package info seem to overwrite the existing - not append to, so then how would apt downgrade? maybe each repo maintainer decides what to insert into the list files?

--------
## Listing packages

### Show all packages

`dpkg -l` gives a helpful output header to tell package status, e.g. 2nd column gives current status. NOTE: I suspect this is only the installed packages. e.g. `dpkg -l | wc -l` gives `~2300` lines. `apt-cache search . | wc -l` gives about 49,000 available packages.

    dpkg -l



### How to see whether a package is currently installed.

To find the "status" of a specific package - i.e. when you know the actual packages name
 
    dpkg -s <package>

To search against all packages that are both available and/or installed - *when you only know part of the packages name* - "node" or "php" a list of all packages 

    aptitude search <search term>

or

```
~$  dpkg -l | grep 
```

---------

##  how to tell what repository a package belongs to

     apt-cache show-pkg <package>
.

    dpkg -s <package>

* source - <http://askubuntu.com/a/8567/388102>

--------

## Package selection policy (for installation)
i.e.

> Before I install a package I'd like to know what version i would get. How do I check the version before installing using apt-get or aptitude on debian or ubuntu?

### To find out what versions are available and known to apt - in a verbose way
i.e. what **could** be installed and  additional information about what repository the package belongs to depend, rdepends etc.  

    apt-cache showpkg <package>

### To find out what versions are available and known to apt
less verbose output and shows:

* installed with version 
* install candidate + version
* available versions
* respositories those versions belong to  

**probably a better command**

    apt-cache policy <package>

e.g.

```
#!shell

% apt-cache policy nodejs
nodejs:
  Installed: 4.2.4-1nodesource1~trusty1
  Candidate: 4.3.2-1nodesource1~trusty1
  Version table:
     4.3.2-1nodesource1~trusty1 0
        500 https://deb.nodesource.com/node_4.x/ trusty/main amd64 Packages
 *** 4.2.4-1nodesource1~trusty1 0
        100 /var/lib/dpkg/status
     0.10.25~dfsg2-2ubuntu1 0
        500 http://archive.ubuntu.com/ubuntu/ trusty/universe amd64 Packages
```




    apt-get -s install <package>


.

* reference - <http://unix.stackexchange.com/a/6286/106525>


### How does apt determine install candidate when multiple versions available?

As per Gilles answer here: <http://unix.stackexchange.com/questions/43165/how-does-apt-get-deal-with-multiple-sources>

> APT will always install the latest version that isn't excluded by [preferences]  
> (http://wiki.debian.org/AptPreferences). Preferences are indicated in the file `/etc/apt/preferences` (and in files under `/etc/apt/preferences.d`).

----------

## Showing a packages dependencies and reverse dependencies

* urban penguin - <https://youtu.be/f_nn70DWYRo?t=11m58s>

show overall package details - which includes dependencies

    apt-cache showpkg <package>

show dependencies directly

    apt-cache depends <package>

show reverse dependencies directly

    apt-cache rdepends <package>


----------

## Unmet dependencies

    apt-cache unmet <package>

* source - <https://youtu.be/f_nn70DWYRo?t=11m19s>

--------

## Related resources

* How to make your own debian packages
    * <https://www.youtube.com/watch?v=LVeHlhJXa7E>
    * Ogden linux group - <https://www.youtube.com/watch?v=fQ6YD0yLYKs>
    * 