[Back to home](Home.md)

# phpmyadmin

* official website - <http://www.phpmyadmin.net/home_page/index.php>
* from best I can tell - this is their **main official docs** - <http://docs.phpmyadmin.net/en/latest/>
***************

## How to disable login for local development installs of phpmyadmin (on ubuntu)

#### Location of phpmyadmin config files - Ubuntu puts config in a non-standard location (I think)

* from <http://docs.phpmyadmin.net/en/latest/config.html#config>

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

To disable  login make the following changes to `/etc/phpmyadmin/config.inc.php` - noting the structure of the blocks - especially the fact the code needs to go in the `if (!empty($dbname)) { //.... }` block.  
This [modify phpmyadmin config on ubuntu guide](https://docs.oseems.com/general/web/phpmyadmin/enable-login-without-password) mentions that sometimes - additional blocks need to be updated, for me the changes below were all that was required.

```
<?php 

// other existing global stuff .............

/* Configure according to dbconfig-common if enabled */
if (!empty($dbname)) {
    /* Authentication type  - THIS NEEDS TO BE CHANGED AS PER BELOW */
    // $cfg['Servers'][$i]['auth_type'] = 'cookie'; // original setting
    $cfg['Servers'][$i]['auth_type'] = 'config';

    if (!empty($dbport) || $dbserver != 'localhost') {
        // existing stuff ...........
    }

        // existing stuff..............

        // Mikes changes to disable login - need to add these lines - start
        $cfg['Servers'][$i]['user'] = 'root';
        $cfg['Servers'][$i]['password'] = '********';
         // Mikes changes to disable login - end

        // more other stuff..............
}

```
#### Fixing **token mismatch error**
After disabling the login, the next problem you will face is being presented with a **token mismatch exception**  to fix it follow the instuctions here - <http://stackoverflow.com/questions/18076499/phpmyadmin-token-mismatch-for-long-time-idle>  
Note: read the answers comments for an explanation of what is going on.  


#### Resources related to disabling login on ubuntu

* official install docs - <http://docs.phpmyadmin.net/en/latest/setup.html>
* heading/section related to `config.inc.php` - <http://docs.phpmyadmin.net/en/latest/setup.html#manually-creating-the-file>
* official phpmyadmin config docs - <http://docs.phpmyadmin.net/en/latest/config.html>