[Bsck to home](Home.md) | [php-home](php.md)


# Installing, configuring managing extensions , troubleshooting PHP installs


Installing PHP in a LAMP environment is well documented - DO give good tutorials - however this section should document the NON-obvious and tricky stuff e.g.

* trouble shooting installs
*  how installs apply to Ubuntuu and  gotchas - LIKE the 
    * PHPMYADMIN step - and how PHPMYADMIN symlinks from `/usr/docs` or something crazy like that
* how to manage a PHPinstall particularly
    * Commands for checking how a PHP install is configured - e.g.you can use a file with `phpinfo()` in it but what other less difficult options are there e.g. `$ php -m` (which I believe is missing info and unfortunatley you need to use)