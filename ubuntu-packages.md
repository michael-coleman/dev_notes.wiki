[Back to home](Home.md)

# Managing packages in Ubuntu

*****************

## How to see whether a package is currently installed.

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