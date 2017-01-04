[Back to home](Home) | [Back to PHP](php)

Compiling PHP from source
=========================

* PHP release source - <http://php.net/downloads.php>

------------------------------------------------------------------------

Setting up systemd unitfile to start php-fpm on reboot
-------------------------------------------------------

### copy pre-generated file `php-src/sapi/fpm/php-fpm.service` to systemd unit file folder

i.e.

    cp /usr/local/src/php-src/sapi/fpm/php-fpm.service /lib/systemd/system/php-fpm.service

### enable the service

    sudo systemctl enable php-fpm.service

**make sure to comment out/disable the "prevent `/tmp` use as well**