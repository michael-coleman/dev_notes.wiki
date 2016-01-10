[Back to home](Home.md)

# Managing packages in Ubuntu

*****************

## How to see whether a package is currently installed.


e.g. to see what `php` packages are installed

    aptitude search php

or

```
~$  dpkg -l | grep php
```

Or can use
```
~$ dpkg --get-selections | grep php
```
From man dpkg
--get-selections [package-name-pattern...]
              Get list of package selections, and write it to stdout. Without a pattern, non-installed packages (i.e. those which  have  been  previously
              purged) will not be shown.


---------

##  how to tell what repository a package belongs to

     apt-cache show-pkg <package>