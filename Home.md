
# Personal dev docs


Android
--------

* [android](android)


------------------------------------------------------------------------------------

Bash utilities and scripting
----------------------------

* [Using Documentation](shell-docs) - using documentation for shell based programs, i.e. `man`, `less` and `info`  
.  
* [General Shell Tools / commands](shell-tools) - including
    * [rsync](rsync) | `wget` | `cp`, `mv`, `rm` | `nmap` | `curl` (command line - see php for "curl for PHP") | `netstat` | `diff` | `find` | `alias` command  
.  

* [Shell text manipulators](shell-text) - including
    * `grep` , `egrep`
    * `awk`
    * [sed](sed) 
    * **Pagers**
    * `less`, `zless` - including using `zless` to view mulitple log files in a single screen  
.  

* [Bash](bash-scripting) - items related to bash command language interpreter itself, e.g.
    * Bash scripting - resources, example code snippets etc
    * bash builtin's - e.g. `pushd`,`popd`, `dirs`, `type` etc 
    * [Using Cron](cron) - this may be better somewhere else e.g. *server* - I just have it here because cron is usually used in conjunction with writing a script
    * command line shortcut keys  
.  
* Working with [time](shell-time), `stat`,`touch` and `date`  
.    
* [Shell combination commands](shell-combos) - common and useful commands which combine multiple shell programs  
.
* [tmux](tmux)


------

## Browser Dev Tools

* [chrome dev tools](chrome)

------

## CSS

* [CSS](css) - technical aspects of CSS & LESS
    * References on structuring/organising CSS and HTML
    * [SASS/SCSS](sass) - getting setup with sass on nodejs.

Note: there is also relevant info and resources in [web design overview page](design)

--------------------------------------------------------------------------------------
Databases
---------

* [MySQL](mysql)
* [phpmyadmin](phpmyadmin)

### Generic SQL concepts

* SQL concepts (programming training) - <https://www.youtube.com/playlist?list=PLaP4v5No8MY4HNLYB8YHnUKGk5qyIz-2_> 

----------------------------------------------------------------------------
Git
---

* [git](git)

-----------------------------------------------------------------------------
Google Search operators
-----------------------

* [google Search operators](google)

------------------------------------------------------------------------------
GIMP
----

* [GIMP](gimp)

----------------------------------------------------------------------------
Grunt
-----

* [Grunt Task Runner](grunt)

------------------------------------------------------------------------------
HTML
----

* [HTML](html)  
contains
    * resources for using HTML entities and unicode characters

------------------------------------------------------------------------------
Javascript
----------

* [javascript](javascript)


----------------------------------------------------------------------------------
Linux/Unix system admin - non graphical
---------------------------------------

* [Linux system admin](linux-system-admin)
    * [Package management](ubuntu-packages)
* [Backing up files/DB's on a remote server](server-backup)  -  i.e. scheduled script which backs up files and / or databases and then getting those backup files off server **Maybe this should be in server section?**
* Bitbucket - markdown guide **GOOD - ULTIMATE GUIDE** - <https://bitbucket.org/tutorials/markdowndemo>

--------------------------------------------------------------------------------
Linux/Unix system admin - graphical
-----------------------------------

* [Linux graphical system](linux-graphical-system)


----------------------------------------------------------------------------------
Node JS +  NPM
--------------

* [node](node)
* [npm](npm)

--------------------------------------------------------------------------
Networking
----------

* [General networking](networking) - all networking stuff, including
    * Routers
    * Wifi
    * MAC spoofing

-------------------------------------------------------------------------
Payment Processing (online)
----------------------------

* [Paypal](paypal)


----------------------------------------------------------------------
PHP
---


* [php - Setting up](php) - installation, configuration, error reporting,  
debuging, running from command line etc
* [php architecture](php-architecture) - Application architecture
    * Includes:
    * "clean URL + front controller" vs. page controllers
* [php language and builtins](php-language) - Language Reference
    * for example includes
    * array manipulation
    * working with dates and time
* [php how to guides](php-how-to) - Tasks that can't be placed in a single
category because they involve multiple aspects of PHP
* [php miscellaneous](php-misc)  
    * Includes:
    * online PHP fiddles 

------------------------------------------------------------------------- 
Security
--------

* [security](security)
    * Fail2ban
    * IDS's - Tripwire
    * Solutions to specific scenarios
    * iptables
    * Mass blocking "bad" countries
    * SSH
    * SSL (secure sockets layer) - enable HTTPS
    * Vulnerability Testing

--------------------------------------------------------------------------
Selenium / Webdriver
---------------------

* [selenium-webdriver](selenium-webdriver)

-------------------------------------------------------------------------

Text editors / IDE's
-----------------------


* [Vim](vim)
* [Phpstorm](phpstorm)


------------------------------------------------------------------------------
Web Design and CSS
--------------------

Note: Design is closely related to content in [css](css)

* [Web Design](design)  
    * Colour - choosing and applying color palettes
    * Free images, background etc resources

--------------------------------------------------------------------------------
Webservers - Apache and nginx
-----------------------------

* [Apache web server](apache) - **Everything** to do with apache is here (except install - which is available online usually)
* [nginx](nginx) - all nginx setup and config etc
* Generic webserver issues
    * [/etc/hosts](etc-hosts) - Configuring `/etc/hosts`  with example
    * Note: `namei -l <path>` is good for debugging 403 forbidden errors.
    * Managing user permissions
        * creating a user `deployer` and adding to a group `admin` - <https://youtu.be/TIaBrUo2944?t=2m27s>
        * giving a group permissions on a web directory - <https://youtu.be/CV8k3vHO9VM?t=54s>
        * **(Fancy way to do it)** - <http://serverfault.com/questions/6895/whats-the-best-way-of-handling-permissions-for-apache2s-user-www-data-in-var>
        * JREAM video tut - <https://www.youtube.com/watch?v=ltjpW_5NRxU>

-------------------------------------------------------------------------------------

zsh
---

* [zsh](zsh)
