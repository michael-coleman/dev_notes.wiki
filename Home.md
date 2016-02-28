# Personal dev docs

********

Android
=======

setup adb

* `sudo apt-get install android-tools-adb`
* `sudo apt-get install android-tools-fastboot`
* `sudo -E adb start-server`
* Make sure developer options and USB debugging enabled on android
* `adb forward tcp:9222 localabstract:chrome_devtools_remote`
* go to `localhost:9222`
* `chrome://inspect/#devices`


    



------
## Bash utilities and scripting

* [Using Documentation](shell-docs.md) - using documentation for shell based programs, i.e. `man`, `less` and `info`  
.  
* [General Shell Tools / commands](shell-tools.md) - including
    * [rsync](rsync.md) | `wget` | `cp`, `mv`, `rm` | `nmap` | `curl` (command line - see php for "curl for PHP") | `netstat` | `diff` | `find` | `alias` command  
.  

* [Shell text manipulators](shell-text.md) - including
    * `grep` , `egrep`
    * `awk`
    * [sed](sed.md) 
    * **Pagers**
    * `less`, `zless` - including using `zless` to view mulitple log files in a single screen  
.  

* [Bash](bash-scripting.md) - items related to bash command language interpreter itself, e.g.
    * Bash scripting - resources, example code snippets etc
    * bash builtin's - e.g. `pushd`,`popd`, `dirs`, `type` etc 
    * [Using Cron](cron.md) - this may be better somewhere else e.g. *server* - I just have it here because cron is usually used in conjunction with writing a script
    * command line shortcut keys  
.  
* Working with [time](shell-time.md), `stat`,`touch` and `date`  
.    
* [Shell combination commands](shell-combos.md) - common and useful commands which combine multiple shell programs  
.
* [tmux](tmux.md)


**********

## Browser Dev Tools

* [chrome dev tools](chrome.md)

******

## CSS

* [CSS](css.md) - technical aspects of CSS & LESS
   * References on structuring/organising CSS and HTML
* [SASS/SCSS](sass.md) - getting setup with sass on nodejs.

Note: there is also relevent info and resources in [web design overview page](design.md)

******

## Database

* [MySQL](mysql.md)
* [phpmyadmin](phpmyadmin.md)

******

## Git

* [git](git.md)

******

## GIMP

* [GIMP](gimp.md)

******

## Grunt

* [Grunt Task Runner](grunt.md)

******

## Javascript

* [javascript](javascript.md)


---------

## Linux (general) system admin

* [Linux system admin](linux-system-admin.md)
    * [Package management](ubuntu-packages.md)


******
## Miscellaneous

* [Backing up files/DB's on a remote server](server-backup.md)  -  i.e. scheduled script which backs up files and / or databases and then getting those backup files off server **Maybe this should be in server section?**
* Bitbucket - markdown guide **GOOD - ULTIMATE GUIDE** - <https://bitbucket.org/tutorials/markdowndemo>

********
## Node JS +  NPM

* [node](node.md)
* [npm](npm.md)

*******
## Networking

* [General networking](networking.md) - all networking stuff, including
    * Routers
    * Wifi
    * MAC spoofing

*******
## Payment Processing (online)

* [Paypal](paypal.md)


********
## PHP

* [php](php.md) - Home - All PHP documentation

********** 
## Security

* [security](security.md)
    * Fail2ban
    * IDS's - Tripwire
    * Solutions to specific scenarios
    * iptables
    * Mass blocking "bad" countries
    * SSH
    * SSL (secure sockets layer) - enable HTTPS
    * Vulnerability Testing

******

## Selenium / Webdriver

* [selenium-webdriver](selenium-webdriver.md)

**************
## Server

* [Server Administration](server.md) - General administration and installation of the **core/base** server components. More specific components e.g. Apache/Nginx, PHP, MySQL, BASH scripting etc, even Ubuntu will likely still have their own sections/pages).  
Includes (amongst other things)
    * [Checklist for new server "base" builds](server-checklist.md) - Considerations and to do list of items when building a new server
    

************
## Text editors / IDE's

* [Vim](vim.md)
* [Phpstorm](phpstorm.md)

*************
## Ubuntu (How to's etc)

* [Ubuntu](ubuntu.md)
    * [Package management](ubuntu-packages.md)


********

## Web Design and CSS

Note: Design is closely related to content in [css](css.md)

* [Web Design](design.md)  
    * Colour - choosing and applying color palettes
    * Free images, background etc resources

********

## Webservers - Apache and nginx

* [Apache web server](apache.md) - **Everything** to do with apache is here (except install - which is available online usually)
* [nginx](nginx.md) - all nginx setup and config etc
* Generic webserver issues
    * [/etc/hosts](etc-hosts.md) - Configuring `/etc/hosts`  with example
    * Note: `namei -l <path>` is good for debugging 403 forbidden errors.
    * Managing user permissions
        * creating a user `deployer` and adding to a group `admin` - <https://youtu.be/TIaBrUo2944?t=2m27s>
        * giving a group permissions on a web directory - <https://youtu.be/CV8k3vHO9VM?t=54s>
        * **(Fancy way to do it)** - <http://serverfault.com/questions/6895/whats-the-best-way-of-handling-permissions-for-apache2s-user-www-data-in-var>
        * JREAM video tut - <https://www.youtube.com/watch?v=ltjpW_5NRxU>


