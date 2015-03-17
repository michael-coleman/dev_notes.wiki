[Bsck to home](Home.md) | [php-home](php.md)


# Installing, configuring managing extensions , troubleshooting PHP installs


Installing PHP in a LAMP environment is well documented - DO give good tutorials - however this section should document the NON-obvious and tricky stuff e.g.

* trouble shooting installs
*  how installs apply to Ubuntuu and  gotchas - LIKE the 
    * PHPMYADMIN step - and how PHPMYADMIN symlinks from `/usr/docs` or something crazy like that

***********
## Commands for checking how a PHP install is configured 
e.g. I have found nothing beats a file with `phpinfo()` in it - but sometimes its a hassle and a bad idea to make an easily browsable file with sensitive info in it.  
For how extension structured / configured see:

* [PHP extensions](php-extensions.md)


**************

 ## check to see if php module is installed on operating system
```
~$ dpkg -l | grep <module>
```
if not installed run:
```
sudo apt-get install php5-<module>
```

************

## Check module is being loaded into the phpwrapper - i.e.

### Easy way - shows modules loaded into php
```
~$ php -m
```

## or , can always
execute a page with phpinfo(); 

## Show config  being parsed by the php engine 
```
~$ php --ini
```
**Note:** This output will only show the **symlinks** of the files that are being parsed.



*******

## phpinfo in terminal
```
$ php -i |  less
```



