[Back to home](Home.md)

# phpmyadmin

* official website - <http://www.phpmyadmin.net/home_page/index.php>
* from best I can tell - this is their **main official docs** - <http://docs.phpmyadmin.net/en/latest/>
***************

## How to disable login for local development installs of phpmyadmin (on ubuntu)

#### **Important !**
from <http://docs.phpmyadmin.net/en/latest/config.html#config>

> On Ubuntu phpmyadmin config file is located at `/etc/phpmyadmin/config.inc.php`

notes contained in comments of `/etc/phpmyadmin/config.inc.php`
```
/**
 * Debian local configuration file
 *
 * This file overrides the settings made by phpMyAdmin interactive setup
 * utility.
```
Note: also, this file seems ** to get read on every page load** - so no need to restart any servers after changes

To disable  login make to following changes to `/etc/phpmyadmin/config.inc.php`

```
<?php 

// other global stuff .............

/* Configure according to dbconfig-common if enabled */
if (!empty($dbname)) {
    /* Authentication type  - CHANGE ORIGINAL CONFIG TO  THIS */
    $cfg['Servers'][$i]['auth_type'] = 'config';

    if (!empty($dbport) || $dbserver != 'localhost') {
        // ...........
    }

        // ..............

        // Mikes chages to disable login
        $cfg['Servers'][$i]['user'] = 'root';
        $cfg['Servers'][$i]['password'] = '********';

        // ..............
}

```



```
#!php

<?php 

// other global stuff .............

/* Configure according to dbconfig-common if enabled */
if (!empty($dbname)) {
    /* Authentication type  - CHANGE ORIGINAL CONFIG TO  THIS */
    $cfg['Servers'][$i]['auth_type'] = 'config';

    if (!empty($dbport) || $dbserver != 'localhost') {
        // ...........
    }

        // ..............

        // Mikes chages to disable login
        $cfg['Servers'][$i]['user'] = 'root';
        $cfg['Servers'][$i]['password'] = '********';

        // ..............
}

```






#### Resources related to disabling login on ubuntu

* official install docs - <http://docs.phpmyadmin.net/en/latest/setup.html>
* heading/section related to `config.inc.php` - <http://docs.phpmyadmin.net/en/latest/setup.html#manually-creating-the-file>
* official phpmyadmin config docs - <http://docs.phpmyadmin.net/en/latest/config.html>